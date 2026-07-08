# 🔒 Steganography Using LSB in C

# Overview

This project implements **Image Steganography** using the **Least Significant Bit (LSB)** technique in the C programming language. It securely hides a secret text message inside a 24-bit BMP image and retrieves the hidden message without causing any noticeable change to the original image.

# Features

* Hide secret text inside a BMP image.
* Extract the hidden message from the stego image.
* Uses the Least Significant Bit (LSB) algorithm.
* Supports 24-bit BMP image format.
* Efficient file handling and bit manipulation.
* Simple command-line interface.

# Technologies Used

* C Programming
* File Handling
* Bit Manipulation
* Image Processing
* 24-bit BMP Images

# Project Working

# Encoding

Secret Message (`secret.txt`)
→ Convert to Binary
→ Read Cover Image (`beautiful.bmp`)
→ Embed Binary Data using LSB
→ Generate Stego Image (`stego_img.bmp`)

# Decoding

Stego Image (`stego_img.bmp`)
→ Extract LSB Bits
→ Convert Binary to Text
→ Recover Secret Message (`output.txt`)

# Learning Outcomes

* Image Steganography concepts
* Least Significant Bit (LSB) algorithm
* File operations in C
* Binary data manipulation
* Secure data hiding techniques

## ▶️ Build

```bash
make
```

## ▶️ Run

### Encode

```bash
./encode beautiful.bmp secret.txt stego_img.bmp
```

### Decode

```bash
./decode stego_img.bmp output.txt
```


