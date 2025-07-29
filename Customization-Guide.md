Here is a **Customization Guide** page in Markdown format for your GitHub project *MicroSprintLab*, explaining where and how to change some common but non-core settings based on your notes. This aims to be clear and concise for users who want to adjust project behavior without digging too deep into the code.

# Customization Guide

This guide explains how to customize some optional settings in the *MicroSprintLab* project. These changes are not essential for running the project but can help tailor it to your preferences or environment.

## Where to Customize Key Settings

### 1. Change the Project Path  
- **File:** `main.py`  
- **Location:** Around line 9  
- **What to change:** The path where your project saves its output or data files.  
- **How:** Open `main.py` and edit the path string on or near line 9 to your desired directory.

### 2. Modify User Messages  
- **File:** `main.py`  
- **What to change:** Text messages shown to users during execution (prompts, notifications, errors).  
- **How:** Search for message strings in `main.py` and customize the wording as you like.

### 3. Adjust the Amount of Time for Operations  
- **File:** `main.py`  
- **Location:** Under the `SetupProject` section or function  
- **What to change:** Time intervals or durations used by the project (such as timers, delays).  
- **How:** Locate the `SetupProject` function or block in `main.py` and modify the time values as needed.

### 4. Edit the README Content  
- **File:** `gitManager.py`  
- **What to change:** Contents or template text of the README file generated or used by the project.  
- **How:** Open `gitManager.py` and look for README-related strings or functions to adjust.

## Summary of Customizable Parts

| Setting            | File          | Location            | Notes                            |
|--------------------|---------------|---------------------|---------------------------------|
| Project save path   | `main.py`     | Line 9              | Change the directory path        |
| User messages      | `main.py`     | Throughout file     | Modify prompt or status text     |
| Time intervals     | `main.py`     | In `SetupProject`   | Adjust timing for operations     |
| README template    | `gitManager.py` | Throughout file    | Customize README text generation |