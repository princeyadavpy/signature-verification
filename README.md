# Signature Verification using Tkinter

A simple Python GUI app for online signature enrollment and verification using Tkinter and NumPy.

## Features
- Draw signature on canvas (mouse/touch)
- Enroll user → saves signature template as `.npz`
- Authenticate → compares new signature with stored template
- Uses DTW + speed + (dummy) pressure stats for similarity

## Requirements
pip install numpy
Tkinter comes with standard Python on most systems.

## Usage
python signature_verification.py

## Buttons
- Enroll → Save signature for a username
- Authenticate → Verify drawn signature against username
- Clear → Clear canvas
- Quit → Exit app

Templates stored in: sig_templates/

## Author
Prince Yadav
