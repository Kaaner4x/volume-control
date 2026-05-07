# Volume Control 🔊

A simple yet effective C console application that modifies the volume of an audio file in `.wav` format by scaling its audio samples by a given factor.

## 📖 How Volume Scaling Works

A standard **WAV** file consists of two main parts:
1. **Header**: The first 44 bytes containing metadata about the file (like sample rate, number of channels, etc.).
2. **Audio Data**: A sequence of 16-bit integers (in this project's scope) representing the audio samples. 

To change the volume, we simply read the 44-byte header and copy it directly to a new file. Then, we read each 16-bit audio sample, multiply it by a floating-point **factor** (e.g., `2.0` to double the volume, or `0.5` to halve it), and write the updated samples to the new file.

## 🎯 Project Purpose

The main objective of this project is to understand file I/O operations in C (`fread`, `fwrite`, `fopen`) and how to manipulate binary data to achieve a real-world effect—altering the amplitude of an audio file.

When a user runs the application, it:
1. **Reads** the source `.wav` file in binary mode.
2. **Multiplies** each audio sample by the user-defined factor.
3. **Generates** a new `.wav` file with the adjusted volume.

## 🚀 How to Run

Follow these steps to compile and run the application on your local machine:

### Prerequisites
- A C compiler such as **GCC** or **Clang** must be installed on your system.

### Steps
1. **Clone the repository**:
   ```bash
   git clone https://github.com/Kaaner4x/volume-control.git
   ```
2. **Navigate to the project directory**:
   ```bash
   cd volume-control
   ```
3. **Compile the application**:
   ```bash
   # On Windows (PowerShell/CMD)
   gcc volume.c -o volume.exe
   
   # On Linux / macOS
   gcc volume.c -o volume
   ```
4. **Usage**: Run the compiled executable by providing an input file, an output file name, and a volume factor.
   ```bash
   # Example: Halving the volume
   ./volume input.wav output.wav 0.5
   
   # Example: Doubling the volume
   ./volume input.wav output.wav 2.0
   ```

## 📄 License

This project is licensed under the [MIT License](LICENSE). See the `LICENSE` file for details.
