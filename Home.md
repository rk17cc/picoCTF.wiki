#  GENERAL

# Table of contents
1. [Obedient Cat](#obedient_cat)
2. [Python Wrangling](#python_wrangling)







# <a name="obedient_cat"></a>Obedient Cat
Author : Syreal

## Description
This file has a flag in plain sight (aka "in-the-clear"). 
[Download Flag](https://mercury.picoctf.net/static/0e428b2db9788d31189329bed089ce98/flag)

## Hints
1. Any hints about entering a command into the Terminal (such as the next one), will start with a '$'... everything after the dollar sign will be typed (or copy and pasted) into your Terminal.
2. To get the file accessible in your shell, enter the following in the Terminal prompt: 
```sh
$ wget https://mercury.picoctf.net/static/0e428b2db9788d31189329bed089ce98/flag
```
3. 
```sh
$ man cat
```
# Approach
simply open the file in text editor.

# flag
```
picoCTF{s4n1ty_v3r1f13d_2fd6ed29}
```

# <a name="python_wrangling"></a>Python Wrangling

## Description
Python scripts are invoked kind of like programs in the Terminal... Can you run 
[this Python script][this python script] using [this password][this password] 
to get [the flag][this flag]?

# Hints
1. Get the Python script accessible in your shell by entering the following command in the Terminal prompt: `$ wget https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/ende.py`
2. `$ man python`

[this python script]: https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/ende.py
[this password]: https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/pw.txt
[this flag]: https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/flag.txt.en

# Approach 1
Run the `python` [script][this python script] `-d` [flag][this flag] and
enter the [password][this password]

# Approach 2
```python
import base64
from cryptography.fernet import Fernet

password = "ac9bd0ffac9bd0ffac9bd0ffac9bd0ff"
b64_password = base64.b64encode(password.encode())
fernet_object = Fernet(b64_password)
with open("flag") as file:
    decrypted_data = fernet_object.decrypt(file.read().encode())
    print(decrypted_data.decode())
```

# what i learned
* command `wget`
* command `python`
* Module Fernet (symmetric encryption)
* Module base64

# Flag
```
picoCTF{4p0110_1n_7h3_h0us3_ac9bd0ff}
```
