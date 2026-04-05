# Python-assignment-part-3
# Product Explorer and Error-Resilient Logger — Part 3

## Overview

This project is a Python application that performs file handling, interacts with a public API, and implements robust error handling. It simulates a real-world system that fetches product data, processes it, and logs errors without crashing.

## Concepts Used

File handling (read, write, append)
API integration using requests
JSON parsing
Exception handling (try-except-finally)
Input validation
Logging with datetime
Loops and conditionals

## Tasks Implemented

Task 1 — File Read and Write
Created python_notes.txt and wrote initial content
Appended additional lines
Read and displayed file contents with line numbers
Counted total lines
Implemented keyword search

Task 2 — API Integration
Fetched product data from DummyJSON API
Displayed formatted product table
Filtered products with rating ≥ 4.5
Sorted filtered products by price (descending)
Fetched products by category
Simulated POST request

Task 3 — Exception Handling
Implemented safe_divide function
Built safe file reader with error handling
Wrapped all API calls with exception handling
Validated user input before API calls

Task 4 — Logging to File
Created error_log.txt
Logged timestamped errors using datetime
Handled both connection errors and HTTP errors
Displayed log file content

## How to Run

Open part3_api_files.ipynb and run all cells
or
Run: python part3_api_files.py

## Project Structure

Product-Explorer-System
part3_api_files.ipynb
part3_api_files.py
python_notes.txt
error_log.txt
README.md

## Submission Checklist

All four tasks implemented
Outputs visible
Exception handling used throughout
Required text files included
Code is well-commented
Uploaded to a public GitHub repository
Repository verified in incognito mode

## Author

Chaitanya Chaudhari
