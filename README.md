# 🚀 Synchronous FIFO Design (Verilog | RTL | Simulation)

## 📌 Overview

This project implements a **Synchronous FIFO (First-In First-Out)** buffer using Verilog HDL.

The FIFO stores data in a queue-like structure where the first data written is the first data read. It is widely used in digital systems for buffering and data transfer between modules.

---

## ⚙️ Features

* Parameterized FIFO depth and width
* Separate read and write pointers
* Status flags:

  * Full
  * Empty
* Synchronous design (single clock)
* Verified using testbench simulation

---

## 🧠 Architecture

### Inputs:

* `clk` → System clock
* `reset` → Reset signal
* `wr_en` → Write enable
* `rd_en` → Read enable
* `din` → Input data

### Outputs:

* `dout` → Output data
* `full` → FIFO full flag
* `empty` → FIFO empty flag

---

## 🔄 Working Principle

* Data is written when `wr_en = 1` and FIFO is not full
* Data is read when `rd_en = 1` and FIFO is not empty
* Write pointer increments on write
* Read pointer increments on read
* Full and empty conditions are generated using pointer comparison

---

## 📁 Folder Structure

```bash
RTL/ → FIFO design files  
tb/  → Testbench for verification  
sim/ → Simulation outputs / waveform  
docs/ → Diagrams / screenshots (optional)  
```

---

## 🔬 Simulation

The FIFO is verified using a testbench that performs:

* Continuous write operations
* Continuous read operations
* Simultaneous read/write
* Full and empty condition checks

<img width="1920" height="961" alt="simulation" src="https://github.com/user-attachments/assets/aeb2e2d9-e665-405c-b6d6-e7e7916cf6c7" />


```
![Waveform](waveform.png)
```

---

## 🛠️ Tools Used

* Verilog HDL
* ModelSim / Vivado

---

## 📊 Key Learnings

* FIFO architecture and buffering concepts
* Pointer-based memory management
* Status flag generation (full/empty)
* Testbench-driven verification

---

## 📌 Future Improvements

* Asynchronous FIFO design
* Gray code pointer implementation
* Integration with AXI/SoC

---

## 👤 Author

**Pratyush Machcha**

