# root-me-wasm-introduction
## 🛠️ Essential Hacker Starter Pack

1. 🕵️‍♂️ **wasm2c**  
   _because we want to have some fun here aint us?_

2. 🖥️ **Virtual Machine (Kali Linux)**  
   _Because running exploits on your main OS is for people who like living dangerously. Kali also makes me feel like a script kiddie, but in a cool way._

3. 🛰️ **MobaXterm**  
   _How else am I supposed to SSH into my VM and pretend I'm in a Hollywood hacking montage?_

4. 🎧 **Playlist**  
   _Working without music is a crime. Here’s my soundtrack for breaking stuff:_  
   [My Hacking Playlist](https://music.youtube.com/playlist?list=PLsaTaTh7fDWEq_JMpTKHqwNzmM3tDFQFy&si=RsgwNSH1G1gUVFfa)

5. ⚡ **XL / Blue / RedBull / Monster / [Insert Caffeinated Potion Here]**  
   _Because sleep is for the weak and segfaults are for the caffeinated._

---
> _“Give me caffeine, a disassembler, and a playlist, and I shall move the world.”_

---
# Starting
what the heck is wasm? after a quick search in the web i found out that this is a way to run assembly/c or any low level code at a web, cool, but how can i get the code?
after a qucik search at the web, i found out that a lot of the programs saves near the index.html another file called index.wasm, that holds the web-asm code. so lets try to redirect the link to indedx.wasm,
and.... great success, we just got a new wasm file to the downloads, cool, but what the heck now?
so after a quick chat with chatGPT (he told me i can do it and i am stronger then i think), we learned about the command:
```bash
wasm2c file.wasm -o file.c
```
this lets us a code that will be a bit more readable then assembly (or we can use IDA, but i saw too much IDA in the last 24 hours, so lets use wasm2c).
and then we get a large c file and headers file, but we know what we are here for, we are here for password_check, so lets search for password at the vim, and that's leads us to the following function:
```c

static void w2c_check_password(u32 w2c_p0) {
  u32 w2c_l1 = 0, w2c_l2 = 0, w2c_l3 = 0, w2c_l4 = 0, w2c_l5 = 0, w2c_l6 = 0, w2c_l7 = 0, w2c_l8 = 0,
      w2c_l9 = 0, w2c_l10 = 0, w2c_l11 = 0, w2c_l12 = 0, w2c_l13 = 0, w2c_l14 = 0, w2c_l15 = 0, w2c_l16 = 0,
      w2c_l17 = 0, w2c_l18 = 0, w2c_l19 = 0, w2c_l20 = 0, w2c_l21 = 0, w2c_l22 = 0, w2c_l23 = 0, w2c_l24 = 0,
      w2c_l25 = 0;
  FUNC_PROLOGUE;
  u32 w2c_i0, w2c_i1, w2c_i2;
  w2c_i0 = w2c___stack_pointer;
  w2c_l1 = w2c_i0;
  w2c_i0 = 32u;
  w2c_l2 = w2c_i0;
  w2c_i0 = w2c_l1;
  w2c_i1 = w2c_l2;
  w2c_i0 -= w2c_i1;
  w2c_l3 = w2c_i0;
  w2c_i0 = w2c_l3;
  w2c___stack_pointer = w2c_i0;
  w2c_i0 = w2c_l3;
  w2c_i1 = w2c_p0;
  i32_store((&w2c_memory), (u64)(w2c_i0) + 28, w2c_i1);
  w2c_i0 = (*Z_envZ_get_passwordZ_iv)();
  w2c_l4 = w2c_i0;
  w2c_i0 = w2c_l3;
  w2c_i1 = w2c_l4;
  i32_store((&w2c_memory), (u64)(w2c_i0) + 24, w2c_i1);
  w2c_i0 = w2c_l3;
  w2c_i0 = i32_load((&w2c_memory), (u64)(w2c_i0) + 24u);
  w2c_l5 = w2c_i0;
  w2c_i0 = w2c_l3;
  w2c_i0 = i32_load((&w2c_memory), (u64)(w2c_i0) + 28u);
  w2c_l6 = w2c_i0;
  w2c_i0 = w2c_l6;
  w2c_i1 = w2c_l5;
  i32_store((&w2c_memory), (u64)(w2c_i0) + 4, w2c_i1);
  w2c_i0 = w2c_l3;
  w2c_i0 = i32_load((&w2c_memory), (u64)(w2c_i0) + 24u);
  w2c_l7 = w2c_i0;
  w2c_i0 = w2c_l7;
  w2c_i0 = w2c_strlen(w2c_i0);
  w2c_l8 = w2c_i0;
  w2c_i0 = w2c_l3;
  w2c_i1 = w2c_l8;
  i32_store((&w2c_memory), (u64)(w2c_i0) + 20, w2c_i1);
  w2c_i0 = 3012u;
  w2c_l9 = w2c_i0;
  w2c_i0 = w2c_l9;
  w2c_MD5_Init(w2c_i0);
  w2c_i0 = w2c_l3;
  w2c_i0 = i32_load((&w2c_memory), (u64)(w2c_i0) + 24u);
  w2c_l10 = w2c_i0;
  w2c_i0 = w2c_l3;
  w2c_i0 = i32_load((&w2c_memory), (u64)(w2c_i0) + 20u);
  w2c_l11 = w2c_i0;
  w2c_i0 = 3012u;
  w2c_l12 = w2c_i0;
  w2c_i0 = w2c_l12;
  w2c_i1 = w2c_l10;
  w2c_i2 = w2c_l11;
  w2c_MD5_Update(w2c_i0, w2c_i1, w2c_i2);
  w2c_i0 = 3168u;
  w2c_l13 = w2c_i0;
  w2c_i0 = 3012u;
  w2c_l14 = w2c_i0;
  w2c_i0 = w2c_l13;
  w2c_i1 = w2c_l14;
  w2c_MD5_Final(w2c_i0, w2c_i1);
  w2c_i0 = w2c_l3;
  w2c_l15 = w2c_i0;
  w2c_i0 = 2704u;
  w2c_l16 = w2c_i0;
  w2c_i0 = w2c_l16;
  w2c_i1 = w2c_l15;
  w2c_hex_to_bytes(w2c_i0, w2c_i1);
  w2c_i0 = w2c_l3;
  w2c_l17 = w2c_i0;
  w2c_i0 = 3168u;
  w2c_l18 = w2c_i0;
  w2c_i0 = w2c_l18;
  w2c_i1 = w2c_l17;
  w2c_i0 = w2c_strcmp(w2c_i0, w2c_i1);
  w2c_l19 = w2c_i0;
  w2c_i0 = w2c_l19;
  if (w2c_i0) {goto w2c_B1;}
  w2c_i0 = w2c_l3;
  w2c_i0 = i32_load((&w2c_memory), (u64)(w2c_i0) + 28u);
  w2c_l20 = w2c_i0;
  w2c_i0 = 1u;
  w2c_l21 = w2c_i0;
  w2c_i0 = w2c_l20;
  w2c_i1 = w2c_l21;
  i32_store8((&w2c_memory), (u64)(w2c_i0), w2c_i1);
  goto w2c_B0;
  w2c_B1:;
  w2c_i0 = w2c_l3;
  w2c_i0 = i32_load((&w2c_memory), (u64)(w2c_i0) + 28u);
  w2c_l22 = w2c_i0;
  w2c_i0 = 0u;
  w2c_l23 = w2c_i0;
  w2c_i0 = w2c_l22;
  w2c_i1 = w2c_l23;
  i32_store8((&w2c_memory), (u64)(w2c_i0), w2c_i1);
  w2c_B0:;
  w2c_i0 = 32u;
  w2c_l24 = w2c_i0;
  w2c_i0 = w2c_l3;
  w2c_i1 = w2c_l24;
  w2c_i0 += w2c_i1;
  w2c_l25 = w2c_i0;
  w2c_i0 = w2c_l25;
  w2c___stack_pointer = w2c_i0;
  goto w2c_Bfunc;
  w2c_Bfunc:;
  FUNC_EPILOGUE;
}
```
its a lot of dump, but after a quick pep talk with chatGPT (i can do it) we realized that this function is checking the password we enter with a stored md5 hash, ok, this is cool, we also know the length (32 chars), so lets do it and get the char using the command strings:
```bash
strings ./index.wasm | grep -E '^[a-f0-9]{32}$'
```
this will get us this output:
```bash
$ strings ./index.wasm | grep -E '^[a-f0-9]{32}$'
936fff76f378ace4cf83a4360cafcc20
```
cool, now we just need to crack this MD5 hash, usually its really really hard, but because its a CTF i guess its one of the know ones, so i decided to use this website:
[CrackStation](https://crackstation.net/)
and pretty quickly we got the following password:
babaaurhum
lets check it in the website:
and we get the output:
**Good job! Your flag is: WASMIsEasy,Right?**
YESSSSSSSS lets gooooooo