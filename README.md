````markdown
# 🔒 Block & 🔓 Unblock Instagram on Windows

This guide shows you how to **block Instagram system-wide** (Brave, Chrome, Edge, everything) using the Windows `hosts` file, and also how to **undo it**.

---

## 🚫 Block Instagram

<details>
<summary><strong>Click to expand instructions</strong></summary>

1. **Open Notepad as Administrator**  
   - Press **Start → Notepad → Right-click → Run as administrator**  

2. **Open the `hosts` file**  
   - In Notepad: **File → Open**  
   - Paste this path:  
     ```
     C:\Windows\System32\drivers\etc\hosts
     ```
   - Change **File type** from *Text Documents* → *All Files*  
   - Open it.

3. **Add these lines at the bottom**:
   ```txt
   127.0.0.1 instagram.com
   127.0.0.1 www.instagram.com
   127.0.0.1 m.instagram.com
````

4. **Save the file** ✅

5. **Clear DNS cache**

   * Open **Command Prompt as Administrator**
   * Run:

     ```sh
     ipconfig /flushdns
     ```

👉 Now Instagram is **blocked system-wide** 🎉

</details>

---

## 🔓 Unblock Instagram

<details>
<summary><strong>Click to expand instructions</strong></summary>

1. **Open Notepad as Administrator**
   (Same as step 1 above)

2. **Open the `hosts` file**
   Path:

   ```
   C:\Windows\System32\drivers\etc\hosts
   ```

3. **Remove the Instagram block entries**
   Delete these lines:

   ```txt
   127.0.0.1 instagram.com
   127.0.0.1 www.instagram.com
   127.0.0.1 m.instagram.com
   ```

   👉 Or, temporarily disable the block by commenting them out with `#`:

   ```txt
   #127.0.0.1 instagram.com
   #127.0.0.1 www.instagram.com
   #127.0.0.1 m.instagram.com
   ```

4. **Save the file** ✅

5. **Clear DNS cache again**

   ```sh
   ipconfig /flushdns
   ```

👉 Now Instagram should **load normally again** 🎉

</details>
```  
