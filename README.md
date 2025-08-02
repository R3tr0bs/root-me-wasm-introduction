# 🕵️‍♂️ Root-Me WASM Introduction  
_A journey into WebAssembly, caffeine addiction, and questionable debugging techniques._

---

## 🛠️ Essential Hacker Starter Pack  
Before you dive into the chaotic world of WASM, make sure you have the following:  

1. 🕵️‍♂️ **wasm2c**  
   _Because deciphering assembly is like trying to read a book written in Morse code._  

2. 🖥️ **Virtual Machine (Kali Linux)**  
   _Running exploits on your main OS is like juggling chainsaws—exciting but not recommended._  

3. 🛰️ **MobaXterm**  
   _SSH into your VM and pretend you’re in a Hollywood hacking montage. Bonus points for typing furiously._  

4. 🎧 **Playlist**  
   _Breaking stuff without music is like coding without semicolons—it just feels wrong._  
   [My Hacking Playlist](https://music.youtube.com/playlist?list=PLsaTaTh7fDWEq_JMpTKHqwNzmM3tDFQFy&si=RsgwNSH1G1gUVFfa)  

5. ⚡ **Caffeine**  
   _Because debugging is 90% staring at the screen and 10% crying into your coffee._  

---

> _“Give me caffeine, a disassembler, and a playlist, and I shall move the world.”_

---

## 🌐 What the Heck is WASM?  
After a quick Google search (and a brief existential crisis), I discovered that WASM is a way to run low-level code (like C or assembly) on the web. Cool, right? But how do we get the code?  

### Step 1: Find the WASM File  
Turns out, many programs save a file called `index.wasm` near their `index.html`. So, I redirected the link to `index.wasm`, and voilà—a shiny new WASM file landed in my downloads folder.  

---

## 🔍 The Password Hunt  
Once I had the WASM file, I knew what I was looking for: the `password_check` function. After some vim magic (and a lot of scrolling), I found this monstrosity:  

```c
static void w2c_check_password(u32 w2c_p0) {
  // ...existing code...
  w2c_MD5_Init(3012u);
  w2c_MD5_Update(3012u, w2c_l10, w2c_l11);
  w2c_MD5_Final(3168u, 3012u);
  // ...existing code...
}
```

Looks like this function checks the password against a stored MD5 hash. We know MD5 hashes are 32 characters long, so let’s extract it using:  
```bash
strings ./index.wasm | grep -E '^[a-f0-9]{32}$'
```

Output:  
```bash
936fff76f378ace4cf83a4360cafcc20
```

---

### Step 2: Crack the MD5 Hash  
Cracking MD5 hashes is usually hard, but this is a CTF, so it’s probably one of the easy ones. I used [CrackStation](https://crackstation.net/) and got the password:  
**babaaurhum**  

---

### Step 3: Victory Dance  
I entered the password on the website, and boom:  
**Good job! Your flag is: WASMIsEasy,Right?**  

YESSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSSS