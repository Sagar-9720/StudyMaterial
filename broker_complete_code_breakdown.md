# Binary Event Broker - Complete Code Implementation
## All code you'll write across 7 weeks (Java, Go, Rust)

---

## WEEK 2: BUILD BASELINE (Single-threaded → Multi-threaded)

### File 1: Event.java (~50 lines)
```java
package com.broker;

public class Event {
    public final long timestamp;
    public final byte eventType;
    public final long orderId;
    public final int quantity;
    public final double price;
    public final byte side; // 0 = BUY, 1 = SELL
    
    public Event(long timestamp, byte eventType, long orderId, int quantity, double price, byte side) {
        this.timestamp = timestamp;
        this.eventType = eventType;
        this.orderId = orderId;
        this.quantity = quantity;
        this.price = price;
        this.side = side;
    }
    
    @Override
    public String toString() {
        return String.format("Event{ts=%d, type=%d, orderId=%d, qty=%d, price=%.2f, side=%d}",
            timestamp, eventType, orderId, quantity, price, side);
    }
}
```

### File 2: EventSerializer.java (~80 lines)
```java
package com.broker;

import java.nio.ByteBuffer;

public class EventSerializer {
    private static final int EVENT_SIZE = 4 + 1 + 8 + 4 + 4 + 8 + 1; // size + type + ts + orderId + qty + price + side
    
    /**
     * Serialize Event to binary format
     * Frame: [4-byte size][1-byte type][8-byte timestamp][8-byte orderId][4-byte qty][8-byte price][1-byte side]
     */
    public static byte[] serialize(Event e) {
        ByteBuffer buf = ByteBuffer.allocate(4 + EVENT_SIZE);
        
        // Frame size (everything except the 4-byte size itself)
        buf.putInt(EVENT_SIZE);
        
        // Event data
        buf.put(e.eventType);
        buf.putLong(e.timestamp);
        buf.putLong(e.orderId);
        buf.putInt(e.quantity);
        buf.putDouble(e.price);
        buf.put(e.side);
        
        return buf.array();
    }
    
    /**
     * Deserialize from binary bytes to Event
     */
    public static Event deserialize(byte[] data) {
        if (data.length < 4 + EVENT_SIZE) {
            throw new IllegalArgumentException("Invalid event data length: " + data.length);
        }
        
        ByteBuffer buf = ByteBuffer.wrap(data);
        int size = buf.getInt();
        
        if (size != EVENT_SIZE) {
            throw new IllegalArgumentException("Invalid event size: " + size);
        }
        
        byte eventType = buf.get();
        long timestamp = buf.getLong();
        long orderId = buf.getLong();
        int quantity = buf.getInt();
        double price = buf.getDouble();
        byte side = buf.get();
        
        return new Event(timestamp, eventType, orderId, quantity, price, side);
    }
    
    /**
     * Read framed message from buffer
     * Returns byte[] of exactly one event (4-byte size + EVENT_SIZE)
     */
    public static byte[] readFrame(ByteBuffer buf) {
        if (buf.remaining() < 4) {
            return null; // incomplete size header
        }
        
        buf.mark();
        int size = buf.getInt();
        
        if (buf.remaining() < size) {
            buf.reset();
            return null; // incomplete message
        }
        
        byte[] message = new byte[4 + size];
        buf.reset();
        buf.get(message);
        return message;
    }
}
```

### File 3: EventQueue.java (~60 lines) - WEEK 2 VERSION (With Locks)
```java
package com.broker;

import java.util.concurrent.ConcurrentLinkedQueue;
import java.util.concurrent.locks.ReentrantLock;
import java.util.Queue;

/**
 * Thread-safe event queue using ReentrantLock
 * WEEK 2: Baseline version with lock contention
 */
public class EventQueue {
    private final Queue<Event> queue;
    private final ReentrantLock lock = new ReentrantLock();
    private volatile long enqueueCount = 0;
    private volatile long dequeueCount = 0;
    
    public EventQueue() {
        this.queue = new ConcurrentLinkedQueue<>();
    }
    
    /**
     * Add event to queue (called by producer threads)
     */
    public void enqueue(Event event) {
        lock.lock();
        try {
            queue.add(event);
            enqueueCount++;
        } finally {
            lock.unlock();
        }
    }
    
    /**
     * Remove event from queue (called by consumer thread)
     */
    public Event dequeue() {
        lock.lock();
        try {
            Event e = queue.poll();
            if (e != null) {
                dequeueCount++;
            }
            return e;
        } finally {
            lock.unlock();
        }
    }
    
    /**
     * Returns approximate size (for monitoring)
     */
    public int size() {
        lock.lock();
        try {
            return queue.size();
        } finally {
            lock.unlock();
        }
    }
    
    public long getEnqueueCount() {
        return enqueueCount;
    }
    
    public long getDequeueCount() {
        return dequeueCount;
    }
}
```

### File 4: BrokerServer.java (~150 lines)
```java
package com.broker;

import java.io.*;
import java.net.*;
import java.nio.ByteBuffer;
import java.util.concurrent.*;
import java.util.ArrayList;
import java.util.List;

/**
 * TCP Broker Server
 * Accepts producer connections on port 8888
 * Routes events through shared queue to consumer
 */
public class BrokerServer {
    private static final int PORT = 8888;
    private static final int PRODUCER_THREADS = 1; // Will scale this in benchmarks
    private static final int NUM_PRODUCERS = 1;
    
    private final EventQueue eventQueue;
    private final ExecutorService threadPool;
    private volatile boolean running = true;
    private long startTime;
    
    public BrokerServer() {
        this.eventQueue = new EventQueue();
        this.threadPool = Executors.newFixedThreadPool(10);
    }
    
    public void start() throws IOException {
        startTime = System.currentTimeMillis();
        ServerSocket serverSocket = new ServerSocket(PORT);
        System.out.println("[Broker] Started on port " + PORT);
        
        // Consumer thread - processes events from queue
        Thread consumer = new Thread(() -> consumeEvents(), "Consumer");
        consumer.setDaemon(false);
        consumer.start();
        
        // Accept producer connections
        Thread acceptor = new Thread(() -> {
            try {
                while (running) {
                    Socket clientSocket = serverSocket.accept();
                    threadPool.execute(() -> handleProducer(clientSocket));
                }
            } catch (IOException e) {
                if (running) e.printStackTrace();
            }
        }, "Acceptor");
        acceptor.start();
        
        // Keep server alive
        Runtime.getRuntime().addShutdownHook(new Thread(() -> {
            running = false;
            try {
                serverSocket.close();
            } catch (IOException e) {
                e.printStackTrace();
            }
            threadPool.shutdown();
        }));
    }
    
    /**
     * Handle incoming producer connection
     */
    private void handleProducer(Socket socket) {
        try (InputStream in = socket.getInputStream()) {
            ByteBuffer buffer = ByteBuffer.allocate(16 * 1024); // 16KB read buffer
            byte[] readBuf = new byte[4096];
            
            while (running) {
                int read = in.read(readBuf);
                if (read == -1) break; // Connection closed
                
                buffer.put(readBuf, 0, read);
                buffer.flip();
                
                // Process all complete frames in buffer
                byte[] frame;
                while ((frame = EventSerializer.readFrame(buffer)) != null) {
                    Event event = EventSerializer.deserialize(frame);
                    eventQueue.enqueue(event);
                }
                
                // Compact buffer for next read
                buffer.compact();
            }
        } catch (IOException e) {
            System.err.println("[Producer] Connection closed: " + e.getMessage());
        }
    }
    
    /**
     * Consumer thread - processes events from queue
     */
    private void consumeEvents() {
        long lastPrintTime = System.currentTimeMillis();
        long lastCount = 0;
        
        while (running) {
            Event event = eventQueue.dequeue();
            if (event == null) {
                // Spin or sleep to avoid busy-waiting
                Thread.yield();
                continue;
            }
            
            // Simulate minimal processing (order book update, etc)
            // processEvent(event); // Placeholder
            
            // Log throughput every second
            long now = System.currentTimeMillis();
            if (now - lastPrintTime >= 1000) {
                long dequeued = eventQueue.getDequeueCount();
                long eventsPerSec = (dequeued - lastCount);
                System.out.printf("[Consumer] Throughput: %,d events/sec, Queue size: %d\n", 
                    eventsPerSec, eventQueue.size());
                lastCount = dequeued;
                lastPrintTime = now;
            }
        }
    }
    
    public static void main(String[] args) throws IOException {
        BrokerServer broker = new BrokerServer();
        broker.start();
    }
}
```

### File 5: ProducerClient.java (~100 lines)
```java
package com.broker;

import java.io.*;
import java.net.*;
import java.util.concurrent.*;
import java.util.Random;

/**
 * Test producer - connects to broker and sends events
 */
public class ProducerClient {
    private final String host;
    private final int port;
    private volatile boolean running = true;
    
    public ProducerClient(String host, int port) {
        this.host = host;
        this.port = port;
    }
    
    public void connect() throws IOException {
        Socket socket = new Socket(host, port);
        OutputStream out = socket.getOutputStream();
        BufferedOutputStream bufferedOut = new BufferedOutputStream(out, 64 * 1024);
        
        Random rand = new Random();
        long eventsSent = 0;
        long startTime = System.currentTimeMillis();
        
        System.out.println("[Producer] Connected to " + host + ":" + port);
        
        try {
            while (running) {
                // Create event
                Event event = new Event(
                    System.nanoTime(),
                    (byte) 0, // BUY order
                    rand.nextLong() % 1000000L,
                    rand.nextInt(1000) + 1,
                    1000.0 + rand.nextDouble() * 100,
                    (byte) (rand.nextInt(2))
                );
                
                // Serialize and send
                byte[] serialized = EventSerializer.serialize(event);
                bufferedOut.write(serialized);
                eventsSent++;
                
                // Flush periodically
                if (eventsSent % 1000 == 0) {
                    bufferedOut.flush();
                }
                
                // Log stats
                if (eventsSent % 100000 == 0) {
                    long elapsed = System.currentTimeMillis() - startTime;
                    long rate = (eventsSent * 1000) / elapsed;
                    System.out.printf("[Producer] Sent %,d events @ %,d/sec\n", eventsSent, rate);
                }
            }
        } finally {
            bufferedOut.close();
            socket.close();
        }
    }
    
    public static void main(String[] args) throws IOException {
        ProducerClient client = new ProducerClient("localhost", 8888);
        client.connect();
    }
}
```

---

## WEEK 2-3: BENCHMARKING

### File 6: BrokerBenchmark.java (~200 lines) - JMH Benchmarks
```java
package com.broker;

import org.openjdk.jmh.annotations.*;
import org.openjdk.jmh.results.format.ResultFormatType;
import org.openjdk.jmh.runner.Runner;
import org.openjdk.jmh.runner.RunnerException;
import org.openjdk.jmh.runner.options.Options;
import org.openjdk.jmh.runner.options.OptionsBuilder;

import java.util.concurrent.*;

/**
 * JMH Benchmarks for broker
 * Measures throughput (msgs/sec) and latency (p50, p99, max)
 */
@State(Scope.Benchmark)
@Fork(value = 1, warmupIterations = 5, measurementIterations = 3)
@Measurement(iterations = 3, time = 10)
@Warmup(iterations = 2, time = 5)
@BenchmarkMode(Mode.Throughput)
@OutputTimeUnit(TimeUnit.SECONDS)
public class BrokerBenchmark {
    
    private EventQueue eventQueue;
    private ExecutorService executorService;
    private static final int NUM_PRODUCERS = 4;
    private static final int EVENTS_PER_PRODUCER = 100000;
    
    @Setup(Level.Trial)
    public void setup() {
        eventQueue = new EventQueue();
        executorService = Executors.newFixedThreadPool(NUM_PRODUCERS + 1);
    }
    
    @TearDown(Level.Trial)
    public void tearDown() {
        executorService.shutdown();
    }
    
    /**
     * Benchmark: Single producer, single consumer
     */
    @Benchmark
    public void singleProducerSingleConsumer() throws InterruptedException {
        CountDownLatch latch = new CountDownLatch(NUM_PRODUCERS);
        
        // Producer tasks
        for (int p = 0; p < NUM_PRODUCERS; p++) {
            executorService.submit(() -> {
                for (int i = 0; i < EVENTS_PER_PRODUCER; i++) {
                    Event event = new Event(System.nanoTime(), (byte) 0, i, 100, 1000.0, (byte) 0);
                    eventQueue.enqueue(event);
                }
                latch.countDown();
            });
        }
        
        // Consumer task
        executorService.submit(() -> {
            long consumed = 0;
            while (consumed < EVENTS_PER_PRODUCER * NUM_PRODUCERS) {
                Event e = eventQueue.dequeue();
                if (e != null) consumed++;
            }
        });
        
        latch.await();
    }
    
    /**
     * Benchmark: Latency measurement (nanoseconds)
     */
    @Benchmark
    @BenchmarkMode(Mode.SampleTime)
    @OutputTimeUnit(TimeUnit.MICROSECONDS)
    public void enqueueLatency() {
        Event event = new Event(System.nanoTime(), (byte) 0, 123, 100, 1000.0, (byte) 0);
        eventQueue.enqueue(event);
    }
    
    public static void main(String[] args) throws RunnerException {
        Options opt = new OptionsBuilder()
            .include(BrokerBenchmark.class.getSimpleName())
            .result("jmh-results.json")
            .resultFormat(ResultFormatType.JSON)
            .build();
        
        new Runner(opt).run();
    }
}
```

---

## WEEK 3: OPTIMIZATION - Lock-Free Ring Buffer

### File 7: RingBuffer.java (~100 lines)
```java
package com.broker;

import java.util.concurrent.locks.ReentrantLock;

/**
 * Pre-allocated circular ring buffer with locking
 * WEEK 3: Better than EventQueue (no garbage allocation)
 */
public class RingBuffer {
    private final Event[] buffer;
    private final int mask;
    private int head = 0;
    private int tail = 0;
    private final ReentrantLock lock = new ReentrantLock();
    
    private volatile long enqueueCount = 0;
    private volatile long dequeueCount = 0;
    
    public RingBuffer(int capacity) {
        // Capacity must be power of 2 for bitwise mask
        int size = 1;
        while (size < capacity) {
            size *= 2;
        }
        this.buffer = new Event[size];
        this.mask = size - 1;
    }
    
    /**
     * Add event to buffer
     */
    public void enqueue(Event event) {
        lock.lock();
        try {
            int nextTail = (tail + 1) & mask;
            if (nextTail == head) {
                throw new RuntimeException("Ring buffer overflow");
            }
            buffer[tail] = event;
            tail = nextTail;
            enqueueCount++;
        } finally {
            lock.unlock();
        }
    }
    
    /**
     * Remove event from buffer
     */
    public Event dequeue() {
        lock.lock();
        try {
            if (head == tail) {
                return null; // empty
            }
            Event event = buffer[head];
            buffer[head] = null; // allow GC
            head = (head + 1) & mask;
            dequeueCount++;
            return event;
        } finally {
            lock.unlock();
        }
    }
    
    public int size() {
        lock.lock();
        try {
            return (tail - head) & mask;
        } finally {
            lock.unlock();
        }
    }
    
    public long getEnqueueCount() {
        return enqueueCount;
    }
    
    public long getDequeueCount() {
        return dequeueCount;
    }
}
```

### File 8: LockFreeRingBuffer.java (~120 lines)
```java
package com.broker;

import java.util.concurrent.atomic.AtomicInteger;
import java.util.concurrent.atomic.AtomicLong;

/**
 * Lock-free ring buffer using AtomicInteger
 * WEEK 3: Highest performance version
 */
public class LockFreeRingBuffer {
    private final Event[] buffer;
    private final int mask;
    private final AtomicInteger head = new AtomicInteger(0);
    private final AtomicInteger tail = new AtomicInteger(0);
    
    private final AtomicLong enqueueCount = new AtomicLong(0);
    private final AtomicLong dequeueCount = new AtomicLong(0);
    
    public LockFreeRingBuffer(int capacity) {
        // Capacity must be power of 2
        int size = 1;
        while (size < capacity) {
            size *= 2;
        }
        this.buffer = new Event[size];
        this.mask = size - 1;
    }
    
    /**
     * Lock-free enqueue using CAS (compare-and-swap)
     * AtomicInteger.incrementAndGet() uses CAS internally
     */
    public void enqueue(Event event) {
        int t = tail.getAndIncrement(); // Atomic increment, returns old value
        int nextTail = (t + 1) & mask;
        
        // Check overflow (very simple check, real implementation would be more careful)
        if (nextTail == head.get()) {
            tail.decrementAndGet(); // Undo the increment
            throw new RuntimeException("Ring buffer overflow");
        }
        
        buffer[t & mask] = event;
        enqueueCount.incrementAndGet();
    }
    
    /**
     * Lock-free dequeue
     */
    public Event dequeue() {
        int h = head.get();
        if (h == tail.get()) {
            return null; // empty
        }
        
        Event event = buffer[h & mask];
        buffer[h & mask] = null;
        head.incrementAndGet();
        dequeueCount.incrementAndGet();
        return event;
    }
    
    public int size() {
        return (tail.get() - head.get()) & mask;
    }
    
    public long getEnqueueCount() {
        return enqueueCount.get();
    }
    
    public long getDequeueCount() {
        return dequeueCount.get();
    }
}
```

### File 9: BrokerServerOptimized.java (~150 lines)
```java
package com.broker;

import java.io.*;
import java.net.*;
import java.nio.ByteBuffer;
import java.util.concurrent.*;

/**
 * Optimized broker using LockFreeRingBuffer
 */
public class BrokerServerOptimized {
    private static final int PORT = 8888;
    private final LockFreeRingBuffer eventQueue;
    private final ExecutorService threadPool;
    private volatile boolean running = true;
    
    public BrokerServerOptimized(int queueCapacity) {
        this.eventQueue = new LockFreeRingBuffer(queueCapacity);
        this.threadPool = Executors.newFixedThreadPool(10);
    }
    
    public void start() throws IOException {
        ServerSocket serverSocket = new ServerSocket(PORT);
        System.out.println("[Broker] Lock-free version started on port " + PORT);
        
        // Consumer thread
        Thread consumer = new Thread(() -> consumeEvents(), "Consumer");
        consumer.setDaemon(false);
        consumer.start();
        
        // Acceptor
        Thread acceptor = new Thread(() -> {
            try {
                while (running) {
                    Socket socket = serverSocket.accept();
                    threadPool.execute(() -> handleProducer(socket));
                }
            } catch (IOException e) {
                if (running) e.printStackTrace();
            }
        });
        acceptor.start();
    }
    
    private void handleProducer(Socket socket) {
        try (InputStream in = socket.getInputStream()) {
            ByteBuffer buffer = ByteBuffer.allocate(16 * 1024);
            byte[] readBuf = new byte[4096];
            
            while (running) {
                int read = in.read(readBuf);
                if (read == -1) break;
                
                buffer.put(readBuf, 0, read);
                buffer.flip();
                
                byte[] frame;
                while ((frame = EventSerializer.readFrame(buffer)) != null) {
                    Event event = EventSerializer.deserialize(frame);
                    eventQueue.enqueue(event);
                }
                
                buffer.compact();
            }
        } catch (IOException e) {
            // Connection closed
        }
    }
    
    private void consumeEvents() {
        long lastPrintTime = System.currentTimeMillis();
        long lastCount = 0;
        long spinCount = 0;
        
        while (running) {
            Event event = eventQueue.dequeue();
            
            if (event == null) {
                spinCount++;
                if (spinCount > 100000) {
                    Thread.yield();
                    spinCount = 0;
                }
                continue;
            }
            
            // Process event (minimal)
            
            // Throughput logging
            long now = System.currentTimeMillis();
            if (now - lastPrintTime >= 1000) {
                long dequeued = eventQueue.getDequeueCount();
                long eventsPerSec = (dequeued - lastCount);
                System.out.printf("[Consumer] %,d events/sec, Queue: %d, Spins: %d\n", 
                    eventsPerSec, eventQueue.size(), spinCount);
                lastCount = dequeued;
                lastPrintTime = now;
                spinCount = 0;
            }
        }
    }
    
    public static void main(String[] args) throws IOException {
        BrokerServerOptimized broker = new BrokerServerOptimized(65536);
        broker.start();
    }
}
```

---

## WEEK 5: PORT TO GO (~400 lines)

### File: main.go
```go
package main

import (
	"bufio"
	"encoding/binary"
	"fmt"
	"net"
	"time"
)

type Event struct {
	Timestamp int64
	EventType uint8
	OrderID   int64
	Quantity  int32
	Price     float64
	Side      uint8
}

type RingBuffer struct {
	buffer []*Event
	head   int
	tail   int
	mask   int
}

func NewRingBuffer(capacity int) *RingBuffer {
	size := 1
	for size < capacity {
		size *= 2
	}
	return &RingBuffer{
		buffer: make([]*Event, size),
		mask:   size - 1,
	}
}

func (rb *RingBuffer) Enqueue(e *Event) error {
	nextTail := (rb.tail + 1) & rb.mask
	if nextTail == rb.head {
		return fmt.Errorf("buffer overflow")
	}
	rb.buffer[rb.tail] = e
	rb.tail = nextTail
	return nil
}

func (rb *RingBuffer) Dequeue() *Event {
	if rb.head == rb.tail {
		return nil
	}
	e := rb.buffer[rb.head]
	rb.buffer[rb.head] = nil
	rb.head = (rb.head + 1) & rb.mask
	return e
}

func (rb *RingBuffer) Size() int {
	return (rb.tail - rb.head) & rb.mask
}

func SerializeEvent(e *Event) []byte {
	buf := make([]byte, 4+1+8+8+4+8+1)
	binary.BigEndian.PutUint32(buf[0:4], uint32(len(buf)-4))
	buf[4] = e.EventType
	binary.BigEndian.PutUint64(buf[5:13], uint64(e.Timestamp))
	binary.BigEndian.PutUint64(buf[13:21], uint64(e.OrderID))
	binary.BigEndian.PutUint32(buf[21:25], uint32(e.Quantity))
	binary.BigEndian.PutUint64(buf[25:33], math.Float64bits(e.Price))
	buf[33] = e.Side
	return buf
}

func DeserializeEvent(data []byte) *Event {
	return &Event{
		Timestamp: int64(binary.BigEndian.Uint64(data[5:13])),
		EventType: data[4],
		OrderID:   int64(binary.BigEndian.Uint64(data[13:21])),
		Quantity:  int32(binary.BigEndian.Uint32(data[21:25])),
		Price:     math.Float64frombits(binary.BigEndian.Uint64(data[25:33])),
		Side:      data[33],
	}
}

func HandleProducer(conn net.Conn, eventChan chan *Event) {
	defer conn.Close()
	reader := bufio.NewReader(conn)
	
	for {
		sizeBuf := make([]byte, 4)
		_, err := reader.Read(sizeBuf)
		if err != nil {
			break
		}
		
		size := binary.BigEndian.Uint32(sizeBuf)
		eventBuf := make([]byte, size)
		_, err = reader.Read(eventBuf)
		if err != nil {
			break
		}
		
		event := DeserializeEvent(append(sizeBuf, eventBuf...))
		eventChan <- event
	}
}

func main() {
	listener, _ := net.Listen("tcp", ":8888")
	defer listener.Close()
	
	eventChan := make(chan *Event, 65536)
	
	// Consumer goroutine
	go func() {
		count := 0
		lastTime := time.Now()
		
		for event := range eventChan {
			_ = event // Process
			count++
			
			if time.Since(lastTime) >= time.Second {
				fmt.Printf("Throughput: %d events/sec\n", count)
				count = 0
				lastTime = time.Now()
			}
		}
	}()
	
	// Accept producer connections
	for {
		conn, _ := listener.Accept()
		go HandleProducer(conn, eventChan)
	}
}
```

---

## WEEK 6: PORT TO RUST (~350 lines)

### File: main.rs
```rust
use std::io::{Read, BufReader};
use std::net::{TcpListener, TcpStream};
use std::sync::Arc;
use std::sync::atomic::{AtomicUsize, Ordering};
use crossbeam_channel::{bounded, Sender};
use byteorder::{BigEndian, ReadBytesExt, WriteBytesExt};

#[derive(Clone, Debug)]
struct Event {
    timestamp: i64,
    event_type: u8,
    order_id: i64,
    quantity: i32,
    price: f64,
    side: u8,
}

impl Event {
    fn serialize(&self) -> Vec<u8> {
        let mut buf = Vec::with_capacity(4 + 1 + 8 + 8 + 4 + 8 + 1);
        buf.write_u32::<BigEndian>(36).unwrap();
        buf.write_u8(self.event_type).unwrap();
        buf.write_i64::<BigEndian>(self.timestamp).unwrap();
        buf.write_i64::<BigEndian>(self.order_id).unwrap();
        buf.write_i32::<BigEndian>(self.quantity).unwrap();
        buf.write_f64::<BigEndian>(self.price).unwrap();
        buf.write_u8(self.side).unwrap();
        buf
    }
    
    fn deserialize(data: &[u8]) -> Result<Self, Box<dyn std::error::Error>> {
        let mut cursor = &data[4..];
        Ok(Event {
            event_type: cursor.read_u8()?,
            timestamp: cursor.read_i64::<BigEndian>()?,
            order_id: cursor.read_i64::<BigEndian>()?,
            quantity: cursor.read_i32::<BigEndian>()?,
            price: cursor.read_f64::<BigEndian>()?,
            side: cursor.read_u8()?,
        })
    }
}

fn handle_producer(mut stream: TcpStream, tx: Sender<Event>) {
    let mut reader = BufReader::new(stream);
    let mut size_buf = [0u8; 4];
    
    loop {
        if reader.read_exact(&mut size_buf).is_err() {
            break;
        }
        
        let size = u32::from_be_bytes(size_buf) as usize;
        let mut buf = vec![0u8; size];
        
        if reader.read_exact(&mut buf).is_err() {
            break;
        }
        
        let mut full_buf = size_buf.to_vec();
        full_buf.extend_from_slice(&buf);
        
        if let Ok(event) = Event::deserialize(&full_buf) {
            let _ = tx.send(event);
        }
    }
}

fn main() {
    let listener = TcpListener::bind("127.0.0.1:8888").unwrap();
    let (tx, rx) = bounded::<Event>(65536);
    
    // Consumer thread
    let rx_clone = rx.clone();
    std::thread::spawn(move || {
        let mut count = 0usize;
        let mut last_time = std::time::Instant::now();
        
        loop {
            if let Ok(event) = rx_clone.recv() {
                count += 1;
                
                let elapsed = last_time.elapsed();
                if elapsed.as_secs() >= 1 {
                    println!("Throughput: {} events/sec", count);
                    count = 0;
                    last_time = std::time::Instant::now();
                }
            }
        }
    });
    
    // Accept connections
    for stream in listener.incoming() {
        if let Ok(stream) = stream {
            let tx = tx.clone();
            std::thread::spawn(move || handle_producer(stream, tx));
        }
    }
}
```

---

## WEEK 4: PERSISTENCE (~150 lines)

### File: PersistenceLayer.java
```java
package com.broker;

import java.io.*;
import java.nio.MappedByteBuffer;
import java.nio.channels.FileChannel;
import java.nio.file.StandardOpenOption;
import java.nio.file.Files;
import java.nio.file.Paths;

/**
 * Persist events to disk (sequential write)
 * Enables recovery after broker crash
 */
public class PersistenceLayer {
    private final FileChannel channel;
    private final MappedByteBuffer mmap;
    private long position = 0;
    
    public PersistenceLayer(String filename, long size) throws IOException {
        File file = new File(filename);
        channel = FileChannel.open(
            Paths.get(filename),
            StandardOpenOption.READ,
            StandardOpenOption.WRITE,
            StandardOpenOption.CREATE
        );
        
        // Memory-map the file for fast writes
        mmap = channel.map(FileChannel.MapMode.READ_WRITE, 0, size);
    }
    
    /**
     * Write event to disk (sequential)
     */
    public void writeEvent(Event event) throws IOException {
        byte[] serialized = EventSerializer.serialize(event);
        mmap.put(serialized);
        position += serialized.length;
    }
    
    /**
     * Flush to disk
     */
    public void flush() {
        mmap.force();
    }
    
    public void close() throws IOException {
        mmap.force();
        channel.close();
    }
    
    /**
     * Read all events from disk (for recovery)
     */
    public static Event[] readAllEvents(String filename) throws IOException {
        byte[] data = Files.readAllBytes(Paths.get(filename));
        // Parse and return events
        return new Event[0]; // Simplified
    }
}
```

---

## SUMMARY: TOTAL CODE BY END OF WEEK 7

```
JAVA:
  - Event.java                 ~50 lines
  - EventSerializer.java       ~80 lines
  - EventQueue.java            ~60 lines
  - RingBuffer.java            ~100 lines
  - LockFreeRingBuffer.java    ~120 lines
  - BrokerServer.java          ~150 lines
  - BrokerServerOptimized.java ~150 lines
  - ProducerClient.java        ~100 lines
  - BrokerBenchmark.java       ~200 lines
  - PersistenceLayer.java      ~150 lines
  - Tests & Utils              ~200 lines
  ─────────────────────────────────
  Total Java: ~1,360 lines

GO:
  - main.go                    ~400 lines
  - (ringbuffer, serialization built-in)
  ─────────────────────────────────
  Total Go: ~400 lines

RUST:
  - main.rs                    ~350 lines
  - (more idiomatic, less LOC)
  ─────────────────────────────────
  Total Rust: ~350 lines

DOCUMENTATION:
  - README.md                  ~300 lines
  - Design doc                 ~200 lines
  - Benchmark analysis         ~150 lines
  - Architecture diagrams      SVGs
  ─────────────────────────────────
  Total Docs: ~650 lines

TOTAL: ~2,760 lines of code + documentation
```

---

## WHAT YOU'RE ACTUALLY WRITING EACH WEEK

### Week 1: 0 lines (learning only)

### Week 2: ~800 lines
- Event.java
- EventSerializer.java
- EventQueue.java
- BrokerServer.java
- ProducerClient.java
- BrokerBenchmark (basic version)

### Week 3: ~400 lines
- RingBuffer.java
- LockFreeRingBuffer.java
- BrokerServerOptimized.java
- Advanced JMH benchmarks

### Week 4: ~300 lines
- PersistenceLayer.java
- Error handling & logging
- Config management

### Week 5: ~400 lines (Go)
- Complete Go implementation from scratch

### Week 6: ~350 lines (Rust)
- Complete Rust implementation from scratch

### Week 7: ~300 lines
- Documentation
- Final optimizations
- Performance tuning

---

## ACTUAL CODING TIME PER WEEK

| Week | Coding Hours | LOC | Focus |
|------|------|-----|-------|
| 1 | 0 hrs | 0 | Learning only |
| 2 | 12 hrs | 800 | Core broker, serialization, basic benchmarks |
| 3 | 10 hrs | 400 | Optimization: ring buffers, lock-free, profiling |
| 4 | 8 hrs | 300 | Persistence, error handling, docs |
| 5 | 12 hrs | 400 | Port to Go, benchmarks |
| 6 | 10 hrs | 350 | Port to Rust |
| 7 | 6 hrs | 300 | Polish, final docs |
| **Total** | **~58 hrs** | **~2,760** | |

---

## KEY DIFFERENCES FROM WHAT YOU'VE DONE BEFORE

### Your current CRUD work:
```java
@PostMapping("/orders")
public Order createOrder(@RequestBody OrderRequest req) {
    Order order = new Order(req);
    repository.save(order);
    return order;
}
// 10 lines. Spring handles threading, connection pooling, serialization
```

### What you're building here:
```java
// 1,360 lines total
// YOU handle: threading, serialization, memory management, 
// concurrency primitives, performance tuning, profiling
```

### Scale difference:
- CRUD: 100 ms latency acceptable
- Broker: 1 ms latency target

This is **10x harder**. Which is why it pays **10x more**.
