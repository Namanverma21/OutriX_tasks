# 📂 File Compression Utility – Powered by Huffman Coding

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Click%20Here-brightgreen?style=for-the-badge)](https://huffman-app.herokuapp.com)
[![YouTube](https://img.shields.io/badge/Watch%20Video-YouTube-red?style=for-the-badge)](https://youtu.be/wWDMmJrxVUk)

---

## 📜 Table of Contents
1. [Overview](#-overview)
2. [How It Works](#-how-huffman-coding-works)
3. [Step-by-Step Process](#-step-by-step-process)
4. [Example Results](#-example-results)
5. [Important Notes](#️-important-notes)
6. [Conclusion](#-conclusion)
7. [Screenshots](#-screenshots)

---

## 📌 Overview
This is a **web-based tool** for compressing and decompressing files using the **Huffman Coding** algorithm — a classic **lossless data compression** method.  

Huffman Coding assigns **shorter binary codes** to frequently occurring characters and **longer codes** to less frequent ones, resulting in optimal compression without losing any data.

---

## 🧠 How Huffman Coding Works
In normal storage, every character uses **8 bits (1 byte)**. Huffman coding reduces space by:
- Counting each character's frequency.
- Building a **Huffman Tree** where the most frequent characters are nearest to the root.
- Assigning **0** for left branches and **1** for right branches during traversal.
- Creating unique binary codes for characters (no code is the prefix of another).
- Saving the Huffman Tree inside the compressed file for decoding later.

**Example:**  
If `e` is the most common letter, it may take **2 bits** instead of 8, reducing file size.

---

## ⚙️ Step-by-Step Process

### **Compression**
1. **Frequency Mapping** – Count occurrences of each unique character.
2. **Min-Heap Creation** – Build a priority queue based on frequency.
3. **Tree Building** – Combine the two smallest nodes until one Huffman Tree remains.
4. **Code Assignment** – Assign binary codes via tree traversal.
5. **File Encoding** – Replace characters with binary codes.
6. **Byte Conversion** – Group bits into bytes and save to `.bin` file.

---

### **Decompression**
1. Read the **Huffman Tree** stored in the file.
2. Convert binary data back into characters using the tree.
3. Reconstruct the original file exactly — **no data loss**.

---

## 📊 Example Results
| File Name                    | Size Before | Size After | Reduction |
|------------------------------|-------------|------------|-----------|
| `testing.txt`                | 48.3 MB     | 25.8 MB    | ~47%      |
| `testing-decompressed.txt`   | 48.3 MB     | 48.3 MB    | 0% (identical to original) |

---

## ⚠️ Important Notes
- Small files (< 500 bytes) may become **larger** after compression due to storing the Huffman Tree.
- Best suited for **large text-based files** (`.txt`, `.c`, `.cpp`, `.html`, `.js`, `.docx`, etc.).

---

## ✅ Conclusion
This project shows how **Huffman Coding** can achieve major size reductions without any loss of information, proving the efficiency of **lossless compression**.

---

## 🖼 Screenshots
### Homepage
![Homepage](static/Homepage.png)

### Compression
![Compress1](static/Compress1.png)  
![Compress2](static/Compress2.png)  

### Decompression
![Decompress1](static/Decompress1.png)  

### Final Results
![Final](static/Final.png)  

---

