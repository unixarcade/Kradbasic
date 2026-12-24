# KRAD BASIC · Signal 1.0.2

**[▶ Launch KRAD BASIC in your browser](https://unixarcade.github.io/Kradbasic/#run)** · [Visit the homepage](https://unixarcade.github.io/Kradbasic/) · [Gumroad](https://luminosity.gumroad.com/)

A free BASIC workbench from Detroit, made by [Luminosity](https://luminosity.livejournal.com/). Write your first loop, wire a button to a VB6 form, or find out what that old disk full of BASIC programs still does.

## Four free downloads

Pick **one**. The live Workbench on GitHub Pages opens the editor from the portable ZIP right in your browser. You can try it without installing anything.

| Edition | Download | First run |
| --- | --- | --- |
| **Windows installer** | [KradBasic_Signal_Setup.msi](https://github.com/unixarcade/Kradbasic/raw/refs/heads/main/KradBasic_Signal_Setup.msi) · 23.5 MiB | Copy the MSI to your PC, double-click it and open **KRAD BASIC Signal** from Start. |
| **Portable / USB** | [KradBasic_Signal_USB.zip](https://github.com/unixarcade/Kradbasic/raw/refs/heads/main/KradBasic_Signal_USB.zip) · 22.0 MiB | Extract the whole ZIP to a folder or a USB drive. Open **START-HERE.html** and choose **Open Workbench**. |
| **macOS** | [KradBasic_Signal_Mac.zip](https://github.com/unixarcade/Kradbasic/raw/refs/heads/main/KradBasic_Signal_Mac.zip) · 21.1 MiB | Unzip in Finder and open **START-HERE.html** on Intel or Apple silicon. Press **⌘ Return** to run. |
| **Linux** | [KradBasic_Signal_Linux.tar.xz](https://github.com/unixarcade/Kradbasic/raw/refs/heads/main/KradBasic_Signal_Linux.tar.xz) · 5.1 MiB | Extract the archive. Open **START-HERE.html** or run `./kradbasic` from the extracted folder. |

**Taking it on a jump drive?** Use the portable ZIP. Keep the extracted folder together and save your own projects outside it. If the live editor won't open, the portable copy works offline in a recent browser.

## Print the Detroit skyline

Press **F5** or tap **Run** to see the opening program. Replace the code with these lines and run it again.

~~~basic
DIM tower(32) AS INTEGER
FOR x = 1 TO 32
    tower(x) = 1 + INT(RND * 10)
NEXT x

FOR y = 10 TO 1 STEP -1
    row$ = ""
    FOR x = 1 TO 32
        IF tower(x) >= y THEN
            row$ = row$ + "#"
        ELSE
            row$ = row$ + " "
        END IF
    NEXT x
    PRINT row$
NEXT y
~~~

Change the roofline by adding `tower(16) = 10` just before the second loop. Try swapping the `#` for a star.

- **Curious about forms?** Choose **77 Lucky**, then **Run** and **Spin**. Switch between **Design** and **Code** to find the click event.
- **Got a VB6 project?** Work on a copy. Open the whole folder with **VB6** so the editor can find the forms and their picture resources.
- **Ready to share?** Save a `.krad` project to keep editing. **More → Build app** exports standalone HTML. **Build EXE** creates an unsigned Windows x64 app that includes the interpreter and opens in a browser.

Signal supports selected QBasic, QB64 and VB6 features, plus KRAD ASM in a virtual machine. Compare the results when bringing over older programs.

## More from Luminosity

Other editions and supporter extras are planned for [Luminosity on Gumroad](https://luminosity.gumroad.com/). Separate book downloads may follow. For lessons today, open **Book** in the Workbench.

[Read my LiveJournal](https://luminosity.livejournal.com/) · [Support KRAD BASIC on Cash App · $unixarcade](https://cash.app/$unixarcade)

<details>
<summary>SHA-256 checksums for the four downloads</summary>

~~~text
d8c293060e2a88f05e4a23fed410172f5f87bc380f99e4877575a26dc84a6c35  KradBasic_Signal_Setup.msi
6dfcacb740a0bdfa90f0579e3ebff7866087f9362e159dacb8480f03a16b4995  KradBasic_Signal_USB.zip
674642fa96b32b438b32eae54e4520b9246d459fe6e9ab6625e9bd24ae080a23  KradBasic_Signal_Mac.zip
443129cd4a144330670d631079b9045ad6d241c3712f840cf1d126cc50d87755  KradBasic_Signal_Linux.tar.xz
~~~

</details>

*Greetz to everyone who ever typed PRINT, handed a friend the keyboard and said “your turn.”*
