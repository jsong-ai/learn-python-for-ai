# Learn Python for AI

### A 3-day hands-on learning journey to master Python fundamentals and start building AI projects.

---

## 📆 Learning Plan

### **Day 1 – Python Basics**
✅ Learn basic syntax, variables, data types, loops, and conditions.  
✅ Practice writing simple programs.  
✅ Run your first script: “Hello, Python!”

**Resources**
- [W3Schools: Python Basics](https://www.w3schools.com/python/python_syntax.asp)
- [Python Official Tutorial](https://docs.python.org/3/tutorial/)
- [Traversy Media: Python Crash Course (YouTube)](https://www.youtube.com/watch?v=JJmcL1N2KQs)

---

### **Day 2 – Functions, Modules, and File Handling**
✅ Define and call functions.  
✅ Use `pip` to install and import modules.  
✅ Read and write files.  
✅ Create a simple utility function (e.g., file logger).

**Resources**
- [Python Functions](https://www.w3schools.com/python/python_functions.asp)
- [Python File Handling](https://www.w3schools.com/python/python_file_handling.asp)

---

### **Day 3 – OpenCV and Computer Vision**
✅ Install OpenCV (`pip install opencv-python`)  
✅ Open your webcam and display video feed.  
✅ Capture frames and experiment with face detection (coming next!).

**Preview Code**
```python
import cv2

cap = cv2.VideoCapture(0)
while True:
    ret, frame = cap.read()
    cv2.imshow('Camera', frame)
    if cv2.waitKey(1) & 0xFF == ord('q'):
        break

cap.release()
cv2.destroyAllWindows()

