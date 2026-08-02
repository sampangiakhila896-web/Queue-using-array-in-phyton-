class Queue:
    def __init__(self, capacity: int):
        """Initializes a fixed-capacity queue using a static array."""
        self.capacity = capacity
        # Pre-allocate a fixed-size array with None elements
        self.array = [None] * capacity  
        self.front = 0
        self.rear = 0
        self.size = 0

    def is_full(self) -> bool:
        """Returns True if the queue has reached max capacity, otherwise False."""
        return self.size == self.capacity

    def is_empty(self) -> bool:
        """Returns True if the queue has no elements, otherwise False."""
        return self.size == 0

    def enqueue(self, item) -> bool:
        """Adds an item to the rear of the queue. Prevents overflow."""
        if self.is_full():
            print("Queue Overflow! Cannot enqueue element.")
            return False
        
        # Place item at the current rear index
        self.array[self.rear] = item
        # Use modulo arithmetic to wrap the pointer circularly 
        self.rear = (self.rear + 1) % self.capacity
        self.size += 1
        return True

    def dequeue(self):
        """Removes and returns the front item. Prevents underflow."""
        if self.is_empty():
            print("Queue Underflow! Cannot dequeue from empty queue.")
            return None
        
        # Retrieve the front item
        item = self.array[self.front]
        self.array[self.front] = None  # Optional: clear memory reference
        # Use modulo arithmetic to wrap the pointer circularly
        self.front = (self.front + 1) % self.capacity
        self.size -= 1
        return item

    def peek(self):
        """Returns the front item without removing it."""
        if self.is_empty():
            print("Queue is empty! Nothing to peek.")
            return None
        return self.array[self.front]

    def display(self):
        """Displays the elements currently active in the queue."""
        if self.is_empty():
            print("Queue: []")
            return
            
        elements = []
        index = self.front
        for _ in range(self.size):
            elements.append(self.array[index])
            index = (index + 1) % self.capacity
        print(f"Queue: {elements}")


# --- Verification & Example Usage ---
if __name__ == "__main__":
    # 1. Create a queue with a strict capacity of 3
    q = Queue(capacity=3)

    # 2. Add elements
    q.enqueue("A")
    q.enqueue("B")
    q.enqueue("C")
    q.display()  # Output: Queue: ['A', 'B', 'C']

    # 3. Test Overflow Protection
    q.enqueue("D")  # Output: Queue Overflow! Cannot enqueue element.

    # 4. View front element
    print(f"Front element: {q.peek()}")  # Output: Front element: A

    # 5. Remove elements
    print(f"Dequeued: {q.dequeue()}")  # Output: Dequeued: A
    q.display()  # Output: Queue: ['B', 'C']

    # 6. Add element into newly freed circular slot
    q.enqueue("D")
    q.display()  # Output: Queue: ['B', 'C', 'D']
    
