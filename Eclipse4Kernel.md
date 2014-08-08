# Using Eclipse CDT to navigate Linux Kernel Source

This is based on [Eclipse guide](wiki.eclipse.org/HowTo_use_the_CDT_to_naviate_Linux_kernel_source)
The version of eclipse that come with centos 7 is too old :-(

1.  Download eclipse and install to /opt  (or any prefer location):

    Eclipse version: 4.4.0  Lunar
    
    >eclipse-parallel-luna-R-linux-gtk-x86_64.tar.gz

2.  Build centos 7 kernel

   >cp /boot/config-3.10.0-123.6.3.el7.x86_64 .config

   >make oldconfig

3. ensure you have the right git branch

    make bzImage

4. Startup eclipse

    >cd /opt

    >./eclipse

5. click **File->New->C Project**  a new window should pop up
6. Fill in project name _centos7kernel_
7. Fill in **Location** to kernel source tree   _.../centos7kernel/linux_3.10/_

8. In the **Project type**:pane, scroll & click the **Makefile project** and select **Empty Project**
9. In the **Tool Chain**:pane, click **Linux GCC**
    ![see picture](images/CDT_setup.png)
10. click **Next** to go to the 2nd page and click **Advanced settings**
11. open the **C/C++ General** selection on the left
12. click **Preprocessor Include Paths,...Macros**
13. click **GNU C** in the **Languages** list
14. Click **CDT User Setting Entries** 
![See picture](images/CDT_User_Setting_Entries.png)
15. Click **Add...**  and Choose **Preprocessor Macros**
![](images/CDT_macros.png)
16. Add any other macros
17. click **indexer**
18. checkmark **Enable project specific settings** box
19. uncheck **index source files not included in the build**
20. click **Paths and Symbols** on the left
![see picture](images/CDT_indexer_centos7kernel.png)
21. Select **Includes** and then **GNU C**
22. Click **Add...**
23. Click **Workspace...** then select kernel's `include` directory.
![](images/CDT_include_centos7kernel.png)
24. Do another **Add...** and add __arch/architecture/include__
![](images/CDT_includes_centos7kernel.png)
25. click the **# Symbols** tab
26. Click **Add...**
27. set **NAME** to __KERNEL__
![](images/CDT_def_KERNEL_centos7kernel.png)
28. set **VALUE** to `1` and click **OK**
29. click the **Source Location**
30. click the small triangle icon next to the project name
31. select the **Filter(empty)** item and click **Edit Filter...**
![](images/CDT_excluded_patterns.png)
32. Click **Add Multiple...** and select arch/* that is to be excluded
33. Click **OK** and **OK** to dismiss that dialog
34. still in **Preprocessor Macros etc**
35. Click **Providers** and select **CDT GCC Build-in Compiler Settings**
36. uncheck **Use global provider shared between projects**
      
![](images/CDT_not_sharing.png)
37. add `-nostdinc` to the **Command to get compiler specs**
![](images/CDT_nostdinc_centos7kernel.png)
38. Check **Allocate console in the Console View**
39. Click **OK** on the Properties dialogue
40. Click **Finish** on the C Project dialogue
41. project will start index
42. 20+ minutes depending on your system
