#  GENERAL

# Table of contents
1. [Obedient Cat](#obedient_cat)
2. [Python Wrangling](#python_wrangling)
3. [Wave a flag](#wave_a_flag)
4. [Nice netcat](#nice_netcat)
5. [Static ain't always noise](#static_is_not_always_noise)
6. [Tab. Tab. Attack](#tab_tab_attack)






# <a name="obedient_cat"></a>Obedient Cat
Author : Syreal

### Description
This file has a flag in plain sight (aka "in-the-clear"). 
[Download Flag](https://mercury.picoctf.net/static/0e428b2db9788d31189329bed089ce98/flag)

### Hints
1. Any hints about entering a command into the Terminal (such as the next one), will start with a '$'... everything after the dollar sign will be typed (or copy and pasted) into your Terminal.
2. To get the file accessible in your shell, enter the following in the Terminal prompt: 
```sh
$ wget https://mercury.picoctf.net/static/0e428b2db9788d31189329bed089ce98/flag
```
3. 
```sh
$ man cat
```
## Approach
simply open the file in text editor.

## flag
```
picoCTF{s4n1ty_v3r1f13d_2fd6ed29}
```

# <a name="python_wrangling"></a>Python Wrangling

### Description
Python scripts are invoked kind of like programs in the Terminal... Can you run 
[this Python script][this python script] using [this password][this password] 
to get [the flag][this flag]?

### Hints
1. Get the Python script accessible in your shell by entering the following command in the Terminal prompt: `$ wget https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/ende.py`
2. `$ man python`

[this python script]: https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/ende.py
[this password]: https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/pw.txt
[this flag]: https://mercury.picoctf.net/static/325a52d249be0bd3811421eacd2c877a/flag.txt.en

## Approach 1
Run the `python` [script][this python script] `-d` [flag][this flag] and
enter the [password][this password]

## Approach 2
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

## what i learned
* command `wget`
* command `python`
* Module Fernet (symmetric encryption)
* Module base64

## Flag
```
picoCTF{4p0110_1n_7h3_h0us3_ac9bd0ff}
```
# <a name="wave_a_flag"></a>Wave a flag
Author : Syreal

### Description
Can you invoke help flags for a tool or binary? [This program][this program] 
has extraordinarily helpful information...

[this program]: https://mercury.picoctf.net/static/f95b1ee9f29d631d99073e34703a2826/warm
### Hints
1. This program will only work in the webshell or another Linux computer.
2. To get the file accessible in your shell, enter the following in the Terminal prompt: `$ wget https://mercury.picoctf.net/static/f95b1ee9f29d631d99073e34703a2826/warm`
3. Run this program by entering the following in the Terminal prompt: `$ ./warm`, but you'll first have to make it executable with `$ chmod +x warm`
4. `-h` and `--help` are the most common arguments to give to programs to get more information from them!
5. Not every program implements help features like `-h` and `--help`.

## Approach
### Try 1
```sh
strings warm | grep pico
```

### Try 2
```sh
./warm -h
```

## flag
```
picoCTF{b1scu1ts_4nd_gr4vy_f0668f62}
```

# <a name="nice_netcat"></a> Nice netcat...
Author : Syreal

### Description
There is a nice program that you can talk to by using this command in a shell:
`$ nc mercury.picoctf.net 21135`, but it doesn't speak English...

## Approach
In bash
```bash
nc mercury.picoctf.net 21135 -o numbers.txt
```

In python
```python
with open("numbers.txt") as file:
    a = file.readlines()
flag = "".join([ chr(int(x.strip(),10)) for x in a ]).strip()
print(flag)
```

## what i learned
1. Using netcat
2. Ascii characters

## flag
```
picoCTF{g00d_k1tty!_n1c3_k1tty!_afd5fda4}
```


# <a name="static_is_not_always_noise"></a>Static ain't always noise
Author :  Syreal

### Description
Can you look at the data in this binary: [static][static]? 
This [BASH script][bash_script] might help!

[static]: https://mercury.picoctf.net/static/0f6ea599582dcce7b4f1ba94e3617baf/static
[bash_script]: https://mercury.picoctf.net/static/0f6ea599582dcce7b4f1ba94e3617baf/ltdis.sh

### Hints
(None)

## Approach
```bash
strings -a -t x static | grep pico
```

## what i learned
1. `objdump -Dj .text $1`
2. `strings -a -t x $1`

## flag
```
picoCTF{d15a5m_t34s3r_6f8c8200}
```

# <a name="tab_tab_attack"></a>Tab, Tab, Attack
Author : Syreal

### Description
Using tabcomplete in the Terminal will add years to your life, esp. 
when dealing with long rambling directory structures and filenames: 
[Addadshashanammu.zip][Addadshashanammu.zip]

[Addadshashanammu.zip]: https://mercury.picoctf.net/static/9689f2b453ad5daeb73ca7534e4d1521/Addadshashanammu.zip

### Hints
1. After `unzip`ing, this problem can be solved with 11 button-presses...(mostly Tab)...

## Approach
```bash
unzip Addadshashanammu
find Addadshashanammu/ -type f -exec strings -a -t x {} \; | grep pico
```

## what i learned
1. unzipping contents
2. find command
3. strings command
4. file command
5. grep command

## flag
```
picoCTF{l3v3l_up!_t4k3_4_r35t!_2bcfb2ab}
```
