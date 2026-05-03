# 🚀 Synchronous FIFO Design in Verilog

## 📌 Overview

This project implements a parameterized synchronous FIFO using Verilog HDL.
It supports safe data transfer with proper full and empty handling.

---

## 🧠 Features

* Parameterized DEPTH and WIDTH
* Circular buffer implementation
* Full and Empty flag generation
* Safe read/write operations
* Synthesizable RTL

---

## 🏗️ Architecture

* Memory array
* Write pointer (wr_ptr)
* Read pointer (rd_ptr)
* Counter for tracking occupancy

---

## ⚙️ Design Details

### Write Operation

* Enabled when `wr_en = 1` and FIFO is not full
* Data written at `wr_ptr`
* Pointer increments circularly

### Read Operation

* Enabled when `rd_en = 1` and FIFO is not empty
* Data read from `rd_ptr`
* Pointer increments circularly

---

## ⚠️ Key Design Considerations

* Avoid overwrite when FIFO is FULL
* Avoid invalid read when FIFO is EMPTY
* `wr_ptr == rd_ptr` ambiguity resolved using counter

---

## 🧪 Verification

* Directed test cases
* Random stimulus using `$random`
* Full and Empty condition validation
* Waveform verification

---

## 📊 Simulation Result

(Insert waveform screenshot here)

---

## 🛠️ Tools Used

* Verilog HDL
* ModelSim / GTKWave

---

## 📌 Future Improvements

* Asynchronous FIFO (CDC handling)
* Gray code pointers
* SystemVerilog assertions
