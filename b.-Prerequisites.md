## Prerequisites
For this project to **work** you require, certain programs to be installed on your PC. 
<br>
- Given below are few things you require to download:
  1. MinGW - GCC and G++ Compiler
- We would also need to delicately install the above.

## MinGW
#### Downloading
To download MinGW, follow the below steps:
- [Click on the hyperlink to be redirected to MediaFire to download MinGW](http://www.mediafire.com/file/r1tfos6g5jbmfvk/mingw-get-setup.exe/file).
 ![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(1).png "MediaFire Download Page")
- Follow the instructions and click on the Download (91KB) button!
 ![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(2).png "Download")
- Once completed, open the installer (or) run the application.
- Ensure the path of the installation be "C:\MinGW".
 ![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(7).png "MinGW")
- Once downloaded, the MinGW installation software ought to open up. If not, search for it on your computer!
![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(8).png "MinGW")
- To install a part of the MinGW compiler, view the below figure and click on "Mark for Installation".
![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(9).png "MinGW")

- Now, click the following packages to install. These are given below.
  1. mingw32-binutils-bin
  2. mingw32-gcc-bin
  3. mingw32-gcc-g++-bin
  4. mingw32-gcc-v3-core-bin
  5. mingw32-gdb-bin
  6. mingw32-gdb-doc
  7. mingw32-gdb-info
  8. mingw32-gdb-lang
  9. mingw32-gdb-lic
  10. mingw32-gdb-man
  11. mingw32-libatomic-dll
  12. mingw32-libgcc-dll
  13. mingw32-libexpat-dll
  14. mingw32-libgmp-dll
  15. mingw32-libgomp-dll
  16. mingw32-libiconv-dll
  17. mingw32-libintl-dll
  18. mingw32-libisl-dll
  19. mingw32-libmpc-dll
  20. mingw32-libmpfr-dll
  21. mingw32-libquadmath-dll
  22. mingw32-libssp-dll
  23. mingw32-libstdc++-dll
  24. mingw32-libz-dll
  25. mingw32-mingw-get-bin
  26. mingw32-mingw-get-gui
  27. mingw32-mingw-get-lic
  28. mingw32-mingwrt-dev
  29. mingw32-mingwrt-dll
  30. mingw32-w32api-dev
  31. mingw32-wsl-features-cfg
  32. msys-base-bin
  33. msys-bash-bin
  34. msys-bzip2-bin
  35. msys-core-bin
  36. msys-core-doc
  37. msys-core-ext
  38. msys-core-lic
  39. msys-coreutils-bin
  40. msys-diffutils-bin
  41. msys-dos2unix-bin
  42. msys-file-bin
  43. msys-findutils-bin
  44. msys-gawk-bin
  45. msys-grep-bin
  46. msys-gzip-bin
  47. msys-less-bin
  48. msys-libbz2-dll
  49. msys-libiconv-dll
  50. msys-libintl-dll
  51. msys-liblzma-dll
  52. msys-libmagic-dll
  53. msys-libregex-dll
  54. msys-libtermcap-dll
  55. msys-make-bin
  56. msys-sed-bin
  57. msys-tar-bin
  58. msys-termcap-bin
  59. msys-texinfo-bin
  60. msys-xz-bin
  61. msys-zlib-dll

- Well, that's it. Whew! Ensure that **all** these 61 packages are there when you install this! (P.S: I literally wrote the whole thing, so yes, it's **that** important.)

- Now that you've done that, let's do the next step. Under the drop-down of "Installation", click "Apply Changes".

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(10).png "MinGW")
- A new tab would open up and click "Apply".

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(11).png "MinGW")
- A new tab would look like this. Please wait for at least 20 minutes for all content to finish downloading.

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(12).png "MinGW")
- Once complete, close the dialogue.

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(13).png "MinGW")

#### Installation & Addition to System Variables
- In Windows 8 and above, follow the below steps.
- In the Search Bar, search "Control Panel" and open it up.

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(14).png "MinGW")
- Click on "System and Security".

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(15).png "MinGW")
- Click on "System" and "Advanced System Settings".

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(16).png "MinGW")
- BE **VERY CAREFUL HERE**. **Anything wrong here can potentially mess up your computer.**
- Click on "Environment Variables".

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(17).png "MinGW")
- Scroll through 'System Variables' until you find "PATH".

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(18).png "MinGW")
- Click on Edit.
  1. You would probably see other paths, so, here's what you need to do.
  2. After the most recent path, type a semicolon ';' and then type:
  3. "C:\MinGW\bin"

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(20).png "MinGW")
- **DO NOT DELETE ANYTHING FROM THE PATH.** *Any mistakes made by you, as a user, will not be contemplated by me, the creator, whatsoever. Please understand that any flaws in instruction-following is the fault of the user, and not of the maker. Refer to Clause 1 of the Main Page.*

#### Testing for Correct Installation
- Open up "CMD" (Command Prompt).
- To check whether you have followed the above steps appropriately, we will run a few commands on CMD to test this.
- I would write the command and would show you the output. If you have received the same output, congratulations, you can move on!

- Type 'path'. If you see C:\MinGW\bin within your path, move on.

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(21).png "")
- Type 'gcc -v'. If you see 'gcc version 8.2.0' at the end, move on.

![alt text](https://github.com/Advik007/IDEPlusPlus/blob/master/Screenshot%20(22).png "MinGW")

### Conclusion
You have thus, successfully completed the prerequisites, if you have seen all the above things.
 
- You may now move on to the next section.
 



