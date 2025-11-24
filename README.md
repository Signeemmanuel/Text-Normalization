# Text Normalization for TTS (FST-based)

## Project Overview

This repository contains a rule-based **Text Normalization** system built using **Finite-State Transducers (FSTs)** via the `pynini` library. The system is designed to convert written cardinal numbers (0 to 1000) into their spoken English forms (e.g., "230" $\rightarrow$ "two hundred and thirty").

This component is critical for Text-to-Speech (TTS) pipelines to ensure deterministic and natural-sounding pronunciation of non-standard words.

## Repository Structure

*   `FST_text_normalization.ipynb`: The main source code containing the grammar definitions, compilation logic, and FAR generation.
*   `number_normalizer.far`: The compiled **Finite-State Archive** (The final artifact requested).
*   `requirements.txt`: Python dependencies.
*   `text_normalization_report.pdf`: Detailed methodology, challenges, and results.

## Installation & Setup

### Prerequisites
This project relies on **Pynini**, which binds to the C++ OpenFST library. **Using Conda is strongly recommended** to avoid complex C++ compilation errors common with standard pip installations.

### Step 1: Clone and Create Environment
```bash
# 1. Create a clean Conda environment
conda create -n text_norm python=3.12
conda activate text_norm

# 2. Install Pynini via Conda-Forge (Easiest method)
conda install -c conda-forge pynini graphviz
```

### Step 2: Install Dependencies
```bash
# Install remaining python bindings
pip install -r requirements.txt
```

## How to Run

### 1. Generate the FAR File
Open `FST_text_normalization.ipynb` in Jupyter or VS Code and run all cells. The notebook will:
1.  Define the FST grammar for units, teens, tens, and hundreds.
2.  Compile the rules into a single optimized FST.
3.  Export the result as `number_normalizer.far`.

### 2. Verify the Output
Since `pynini` and `pywrapfst` have different internal memory representations for C++ objects, you cannot simply cast the loaded object.

Use the following script to verify the `.far` file works correctly:

```python
import pynini
import pywrapfst as fst
import tempfile
import os

def test_far(filename, inputs=["21", "150", "1000"]):
    # 1. Open Archive
    reader = fst.FarReader.open(filename)
    raw_fst = reader.get_fst()
    
    # 2. Bridge Compatibility (Write to buffer -> Load back to Pynini)
    fd, temp_path = tempfile.mkstemp(suffix=".fst")
    os.close(fd)
    try:
        raw_fst.write(temp_path)
        model = pynini.Fst.read(temp_path)
        
        print(f"Grammar Loaded: {model.num_states()} states")
        
        for text in inputs:
            lattice = pynini.accep(text, token_type="utf8")
            result = pynini.shortestpath(pynini.compose(lattice, model))
            print(f"{text:<5} -> {result.string(token_type='utf8')}")
            
    finally:
        if os.path.exists(temp_path): os.remove(temp_path)

test_far("number_normalizer.far")
```

## Technical Implementation Notes

### 1. Grammar Scope
The system handles:
*   **Units & Teens:** (0-19)
*   **Tens:** (20, 30... 90) and Compound Tens (21-99).
*   **Hundreds:** Exact (100, 200) and Compound (125 $\rightarrow$ "one hundred and twenty five").
*   **Thousands:** Edge case for 1000.
