# How to Split Your C: Drive into C:, D: and E: on Windows 11 (Without Losing Data)

*A complete, step-by-step guide with commands, real errors, and fixes, based on a real-world walkthrough.*

---

## Table of Contents

1. [Overview](#1-overview)
2. [Before You Start](#2-before-you-start)
3. [Step 1: Open Disk Management and Check Shrink Space](#3-step-1-open-disk-management-and-check-shrink-space)
4. [Step 2: Understand Why Shrink Space Is Small](#4-step-2-understand-why-shrink-space-is-small)
5. [Step 3: Free Up Shrinkable Space](#5-step-3-free-up-shrinkable-space)
6. [Step 4: Re-check Shrink Space](#6-step-4-re-check-shrink-space)
7. [Step 5: Choose Your Method](#7-step-5-choose-your-method)
8. [Method A: Built-in Windows Tool](#8-method-a-built-in-windows-tool-small-partitions)
9. [Method B: MiniTool Partition Wizard (Larger Partitions)](#9-method-b-minitool-partition-wizard-free-larger-partitions)
10. [Step 6: Restore Your Settings](#10-step-6-restore-your-settings)
11. [Step 7: Final Verification](#11-step-7-final-verification)
12. [Errors and Solutions (Troubleshooting)](#12-errors-and-solutions-troubleshooting)
13. [Command Cheat Sheet](#13-command-cheat-sheet)
14. [Final Checklist](#14-final-checklist)
15. [Key Takeaways](#15-key-takeaways)

---

## 1. Overview

**Goal:** Take one large `C:` drive and divide it into three drives: `C:`, `D:`, and `E:`, without deleting any data.

**Example system used in this guide**

| Item | Value |
|---|---|
| OS | Windows 11 |
| Disk | Disk 0, SanDisk 256 GB SSD (238.47 GB usable) |
| Partition style | GPT, Basic |
| C: size (before) | 237.31 GB |
| C: used | ~70 GB |
| C: free | ~165 GB |
| Other partitions | EFI System (200 MB), Reserved (16 MB), Recovery (974 MB) |

**Final result**

| Drive | Label | Size |
|---|---|---|
| C: | Windows + apps | 120 GB |
| D: | Data1 | 58.31 GB |
| E: | Data2 | 59 GB |

> The EFI, Reserved, and Recovery partitions must **never** be touched. They are needed to boot and repair Windows.

---

## 2. Before You Start

- **Back up important files** to a USB drive or cloud storage. Partitioning is safe, but a power cut during a resize can corrupt data.
- **Plug in your charger** if you are on a laptop.
- **Do not turn off the computer** during any resize operation.
- You need an **administrator account**.
- Make sure you have a plan for sizes. Keep C: at least **30 to 50 GB larger than the space it currently uses**.

**Size planning formula**

```
C: new size  = C: used space + comfortable free space (e.g. 70 GB + 50 GB = 120 GB)
D: + E: size = Total disk - C: new size
```

---

## 3. Step 1: Open Disk Management and Check Shrink Space

1. Press **Windows key + X**.
2. Click **Disk Management**.

   *Shortcut:* press **Windows key + R**, type the command below, and press Enter:

   ```
   diskmgmt.msc
   ```

3. Right-click **C:** and choose **Shrink Volume...**
4. Look at **"Size of available shrink space in MB"**.

**What happened in this case**

| Field | Value |
|---|---|
| Total size before shrink | 243005 MB |
| Available shrink space | **5214 MB (~5 GB)** |

Even though C: had around 155 GB free, Windows only allowed about 5 GB to be shrunk. That is a very common problem. The next section explains why.

---

## 4. Step 2: Understand Why Shrink Space Is Small

Windows can only shrink a volume up to the point where **unmovable files** are located at the end of the drive. The usual causes are:

- **Hibernation file** (`hiberfil.sys`)
- **Page file** (`pagefile.sys`)
- **System Restore / Shadow Copies** data
- Other protected system files (for example parts of the MFT)

Free space on the drive does not matter if these files sit in the way. The fix is to temporarily remove them, restart, shrink, and then switch them back on.

The message in the Shrink window confirms this:

> *"You cannot shrink a volume beyond the point where any unmovable files are located."*

---

## 5. Step 3: Free Up Shrinkable Space

Do these three things in order, then restart.

### 3.1 Turn Off Hibernate

1. Click Start and type **cmd**.
2. Right-click **Command Prompt** and choose **Run as administrator**.
3. Click **Yes** on the User Account Control prompt.
4. Confirm the title says **Administrator: Command Prompt** and the path is `C:\Windows\System32>`.
5. Run:

```
powercfg /h off
```

If it works, **no message appears** and you simply get a new prompt. That means success.

> **Tip (Windows 11):** Press **Windows key + X** and choose **Terminal (Admin)** to open an elevated terminal quickly.

### 3.2 Temporarily Disable the Page File

1. Press **Windows key + R**, type the command below, and press Enter:

   ```
   SystemPropertiesAdvanced
   ```

2. In the **Advanced** tab, under **Performance**, click **Settings...**
3. In **Performance Options**, open the **Advanced** tab.
4. Under **Virtual memory**, click **Change...**
5. **Untick** "Automatically manage paging file size for all drives".
6. Select **C:**, choose **No paging file**, and click **Set**.
7. A warning appears. Click **Yes**.

   > *"If you disable the paging file or set the initial size to less than 1 megabyte and a system error occurs, Windows might not record details that could help identify the problem. Do you want to continue?"*
   > This is normal because the change is only temporary.

8. Click **OK** on every window. If Windows asks to restart, choose **Restart Later**.

> Note: The "Total paging file size" may still show the old value (for example 5120 MB) until you restart. This is expected.

### 3.3 Delete System Restore Points

1. Press **Windows key + R**, type the command below, and press Enter:

   ```
   SystemPropertiesProtection
   ```

   (Or search for **Create a restore point** in the Start menu.)

2. Select **C:** and click **Configure...**
3. Choose **Disable system protection**.
4. Click **Delete** to remove all restore points.
5. Confirm by clicking **Continue**. You will see the message:

   > *"The restore points were deleted successfully."*

6. Click **Close**.
7. If you see **"Are you sure you want to turn off system protection on this drive?"**, click **Yes**.
8. Click **OK** on the remaining windows.

### 3.4 Restart the Computer

Restart now. This is mandatory, since the page file is only removed after a reboot.

**Optional check after restart:** open the Performance Options, Advanced tab again. **Total paging file size** should show **0 MB**.

---

## 6. Step 4: Re-check Shrink Space

1. Open **Disk Management** (`diskmgmt.msc`).
2. Right-click **C:** and choose **Shrink Volume...**

**Result in this case**

| Field | Before | After |
|---|---|---|
| Available shrink space | 5214 MB | **49181 MB (~48 GB)** |
| Free space on C: | 155.36 GB | 164.87 GB |

This is a big improvement, but it is still not enough if you need more than about 48 GB. At this point you have two choices.

---

## 7. Step 5: Choose Your Method

| | Method A: Windows Disk Management | Method B: MiniTool Partition Wizard Free |
|---|---|---|
| Max extra space | Limited (~48 GB here) | Much larger (117 GB here) |
| Extra software | None | Yes (free) |
| Difficulty | Easy | Easy to Medium |
| Best for | Small D: / E: drives | Large D: / E: drives |

> **Why the difference?** Windows' built-in tool cannot move unmovable files. MiniTool relocates them while resizing, so it can shrink C: much further.

---

## 8. Method A: Built-in Windows Tool (Small Partitions)

Example: split about 48 GB into D: and E: (24 GB each).

### A.1 Shrink C:

1. Right-click **C:** and choose **Shrink Volume...**
2. Keep **49181** (the maximum) in "Enter the amount of space to shrink in MB".
3. Click **Shrink**.
4. A black **Unallocated** block appears next to C:.

### A.2 Create D:

1. Right-click the **Unallocated** space and choose **New Simple Volume...**
2. Click **Next**.
3. Set size to **24000** MB (about 24 GB).
4. Assign drive letter **D**.
5. File system **NTFS**, tick **Perform a quick format**.
6. Click **Finish**.

### A.3 Create E:

1. Right-click the remaining **Unallocated** space and choose **New Simple Volume...**
2. Leave the default (maximum) size.
3. Assign drive letter **E**.
4. File system **NTFS**, quick format, **Finish**.

Then skip to [Step 6: Restore Your Settings](#10-step-6-restore-your-settings).

---

## 9. Method B: MiniTool Partition Wizard Free (Larger Partitions)

Example: C: = 120 GB, D: = 58.31 GB, E: = 59 GB.

### B.1 Download and Install

- Download **MiniTool Partition Wizard Free** **only from the official MiniTool website**.
- Install it and launch it. The **Partition Management** tab lists your disk.
- In this guide, the disk looked like this:

| Partition | File system | Size | Role |
|---|---|---|---|
| (unnamed) | FAT32 | 200 MB | EFI System |
| (unnamed) | Other | 16 MB | Reserved |
| C: | NTFS | 237.31 GB | Data / Boot |
| (unnamed) | NTFS | 974 MB | Recovery |

### B.2 Resize C:

1. Select **C:** in the list or in the disk map at the bottom.
2. Click **Move/Resize Partition** in the right-hand panel (or right-click C: and choose **Move/Resize**).
3. In the **Move/Resize Partition** window you will see:

   | Field | Initial value |
   |---|---|
   | Unallocated Space Before | 0.00 GB |
   | Partition Size | 237.31 GB |
   | Unallocated Space After | 0.00 GB |
   | Used | 70.23 GB |

4. Set **Partition Size** to **120** (GB) and press **Tab**.
5. **Unallocated Space After** should automatically become about **117.31 GB**. If not, type **117.31**.
6. Keep **Unallocated Space Before** at **0.00**.
7. Click **OK**.

The main window now shows:

| Partition | Size |
|---|---|
| C: | 120 GB |
| Unallocated | 117.31 GB |

> **Important:** This is only a pending preview until the operation is applied. If you see an **Apply** button (usually at the bottom-left, with a tick icon), click it and confirm with **Yes**. If the tool asks to restart, choose **Restart Now** and **do not power off** while the progress screen runs. If the bottom of the window is cut off, **maximize** the window using the square button at the top right.

### B.3 Create D:

1. Select the **Unallocated (117.31 GB)** block.
2. Click **Create Partition** in the right-hand panel.
3. Fill in:

   | Field | Value |
   |---|---|
   | Partition Label | Data1 |
   | Create As | Primary |
   | Drive Letter | D: |
   | File System | NTFS |
   | Cluster Size | Default |
   | Unallocated Space Before | 0.00 GB |
   | Partition Size | 58.31 GB |
   | Unallocated Space After | 59.00 GB |

4. Click **OK**.

### B.4 Create E:

1. Select the remaining **Unallocated (~59 GB)** block.
2. Click **Create Partition**.
3. Fill in:

   | Field | Value |
   |---|---|
   | Partition Label | Data2 |
   | Drive Letter | E: |
   | File System | NTFS |
   | Partition Size | 59 GB (default, use all) |

4. Click **OK**, then **Apply** if the button is shown.

### B.5 Result

| Drive | Label | File system | Size |
|---|---|---|---|
| C: | n/a | NTFS | 120 GB |
| D: | Data1 | NTFS | 58.31 GB |
| E: | Data2 | NTFS | 59 GB |

### B.6 Alternative: Create D: and E: in Disk Management

If MiniTool gives you trouble creating partitions, use Windows instead:

1. Open `diskmgmt.msc`.
2. Right-click the **Unallocated** space and choose **New Simple Volume...**
3. Size **58000** MB, letter **D**, NTFS, quick format, **Finish**.
4. Repeat for the remaining space with letter **E**.

---

## 10. Step 6: Restore Your Settings

Everything you switched off earlier should now be switched back on. **Do not skip this step.**

### 6.1 Turn the Page File Back On (Most Important)

1. Press **Windows key + R**, type:

   ```
   SystemPropertiesAdvanced
   ```

2. **Advanced** tab, **Performance**, **Settings...**
3. **Advanced** tab, **Virtual memory**, **Change...**
4. **Tick** "Automatically manage paging file size for all drives".
5. C: should show **System managed**.
6. Click **OK** on all windows.
7. **Restart** the computer.

**How to verify:** The Performance Options, Advanced tab should show **Total paging file size** greater than 0 (in this case **5120 MB**, up from 0 MB).

### 6.2 Turn System Protection Back On (Recommended)

1. Press **Windows key + R**, type:

   ```
   SystemPropertiesProtection
   ```

2. Select **C:** and click **Configure...**
3. Choose **Turn on system protection**.
4. Set **Max Usage** to **2% to 5%**.
5. Click **OK**.

### 6.3 Hibernate (Optional)

Most people do not need it, and leaving it off saves several GB on C:. If you need Hibernate, open an **Administrator** Command Prompt and run:

```
powercfg /h on
```

---

## 11. Step 7: Final Verification

1. Open **File Explorer**, **This PC**.
2. You should see:
   - **Local Disk (C:)** about 120 GB
   - **Data1 (D:)** about 58 GB
   - **Data2 (E:)** about 59 GB
3. Open **Disk Management** and confirm there is no leftover black **Unallocated** space.
4. Confirm the EFI, Reserved, and Recovery partitions are unchanged.
5. Create a test file on D: and E: to confirm they are writable.

**Bonus: move user folders to D:**
Right-click **Documents**, **Downloads**, **Pictures**, and so on, then choose **Properties, Location, Move...** and select a folder on D:.

---

## 12. Errors and Solutions (Troubleshooting)

### Error 1: Only about 5 GB can be shrunk

**Symptom:** "Size of available shrink space" is tiny (for example 5214 MB) even though C: has lots of free space.

**Cause:** Unmovable files (hibernation file, page file, restore points) at the end of the volume.

**Solution:** Follow [Step 3](#5-step-3-free-up-shrinkable-space): disable hibernate, disable the page file, delete restore points, restart. If it is still too small, use [Method B](#9-method-b-minitool-partition-wizard-free-larger-partitions).

---

### Error 2: "This command requires administrator privileges and must be executed from an elevated command prompt."

**Symptom:**

```
C:\Users\Humza>powercfg /h off
This command requires administrator privileges and must be executed from an elevated command prompt.
```

**Cause:** Command Prompt was opened in normal mode.

**Solution:**
1. Close that window.
2. Search **cmd**, right-click **Command Prompt**, choose **Run as administrator**, then click **Yes**.
3. Confirm the prompt shows `C:\Windows\System32>`.
4. Run `powercfg /h off` again.

**Success looks like:** no error message and a fresh prompt.

---

### Error 3: Warning when disabling the paging file

**Message:** *"If you disable the paging file or set the initial size to less than 1 megabyte and a system error occurs, Windows might not record details..."*

**Cause:** Standard Windows warning.

**Solution:** Click **Yes**. It is safe because the change is temporary. Re-enable the page file afterwards.

---

### Error 4: Paging file still shows 5120 MB after clicking Set

**Cause:** Windows shows the old value until a restart.

**Solution:** Click **OK** everywhere, finish the other steps, and **restart**. After the restart it will show **0 MB**.

---

### Error 5: "Apply" button is not visible in MiniTool

**Cause:** The window is cropped or not maximized, or the tool is showing a preview.

**Solution:**
1. **Maximize** the MiniTool window (square button at the top right, or double-click the title bar).
2. Look for **Apply** (tick icon) at the bottom-left.
3. If not found, open the menu (hamburger icon) at the top right and look for the option to apply pending operations.
4. Confirm the result by checking that the partition sizes in Disk Management match your plan.

---

### Error 6: Wrong "Advanced" page opens

**Symptom:** You see *Settings, System, Advanced* with options like "End task", "Run dialog", "Enable long paths", "Remote Desktop". That is the developer settings page, **not** the one you need.

**Solution:** Use the Run command instead:
1. **Windows key + R**
2. Type:

   ```
   SystemPropertiesAdvanced
   ```

3. Press Enter. The classic **System Properties** window opens.

**Other ways:** Search **View advanced system settings (Control panel)**, or go to Settings, System, About, **Advanced system settings**.

---

### Error 7: Wrong tab on the Performance Options window

**Symptom:** You only see "Visual Effects" options (animations, shadows, and so on).

**Solution:** Click the **Advanced** tab at the top of the same window, then **Virtual memory, Change...**

---

### Error 8: "Are you sure you want to turn off system protection?" and "This will delete all restore points"

**Cause:** Normal confirmation dialogs while disabling System Protection.

**Solution:** Click **Continue** and then **Yes**. You can turn it on again after partitioning.

---

### Error 9: Shrink amount is still too small after all steps

**Cause:** Other unmovable files remain.

**Solutions:**
- Use **MiniTool Partition Wizard Free** (Method B).
- Run **Disk Cleanup** and empty the Recycle Bin.
- Optionally check the file system with:

  ```
  chkdsk C: /f
  ```

  (Run in an Administrator Command Prompt, then restart when asked.)

---

### Error 10: Disk Management does not let you create more than 4 partitions

**Cause:** This applies to **MBR** disks. Your disk was **GPT**, so this is not an issue here.

**Solution:** Check the partition style in Disk Management (right-click the disk, Properties, Volumes). GPT allows many partitions.

---

## 13. Command Cheat Sheet

| Purpose | Command | Where to run |
|---|---|---|
| Open Disk Management | `diskmgmt.msc` | Win + R |
| Open System Properties (Advanced) | `SystemPropertiesAdvanced` | Win + R |
| Open System Protection | `SystemPropertiesProtection` | Win + R |
| Turn Hibernate **off** | `powercfg /h off` | Admin Command Prompt |
| Turn Hibernate **on** | `powercfg /h on` | Admin Command Prompt |
| Check disk for errors | `chkdsk C: /f` | Admin Command Prompt |

---

## 14. Final Checklist

**Before**
- [ ] Backup of important files
- [ ] Charger connected (laptop)
- [ ] Sizes planned

**Free up shrink space**
- [ ] `powercfg /h off` run as Administrator
- [ ] Page file set to **No paging file**
- [ ] System Protection disabled and restore points deleted
- [ ] Computer restarted
- [ ] Shrink space re-checked

**Partition**
- [ ] C: resized (Windows Shrink or MiniTool)
- [ ] D: created (NTFS)
- [ ] E: created (NTFS)
- [ ] Pending operations applied

**Restore**
- [ ] Page file set back to **Automatically manage**
- [ ] Computer restarted
- [ ] System Protection turned back on (2% to 5%)
- [ ] Hibernate turned on only if needed

**Verify**
- [ ] C:, D:, E: visible in This PC
- [ ] No leftover Unallocated space
- [ ] EFI and Recovery partitions untouched

---

## 15. Key Takeaways

- Large free space on C: does **not** mean you can shrink it by the same amount. **Unmovable files** are the limit.
- Temporarily disabling **Hibernate, Page File, and System Restore** frees up shrinkable space.
- The built-in Windows tool is perfect for small partitions. For large ones, use **MiniTool Partition Wizard Free**.
- Always **restart** after changing the page file.
- Always **turn your settings back on** when you are done.
- Never modify the **EFI, Reserved, or Recovery** partitions.
- Back up first. Resizing is safe, but surprises happen.

---

*If this guide helped you, share it with someone who is stuck on the "Shrink Volume only shows a few GB" problem.*

**Tags:** `#Windows11` `#DiskManagement` `#Partition` `#TechGuide` `#Troubleshooting` `#MiniTool`
