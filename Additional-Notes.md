## Printing Process
The scripts chooses among three different printing processes depending on the arrangement and content of the `config_left`, `config_right`, and `config_bottom` sections. Below is a detailed explanation of each process, including restrictions and behaviors based on different factors.

### 1. **Using `config_left` and `config_bottom`**

If your configuration includes only `config_left` and `config_bottom`, and the output of `config_bottom` is less than or equal to 8 lines, then most of the output is printed live. 
> **Note:** If config_bottom contains 8 items, the output of the bottom section may not necessarily include 8 lines. In some cases, a single item can generate multiple lines in the output. For example, the info_gpu output could produce two lines if both an integrated and a dedicated GPU are present.

- First, the logo and the config_bottom section are printed.
- Then, the content of the main config_left column is printed live as information becomes available from different `info` functions.

#### Why the 8-Line Restriction?
The restriction exists to prevent terminal scrolling in environments with small terminal height. If the `config_bottom` section has too many lines, the terminal scrolls. As a result, moving the cursor up by a relative number of lines will not return it to the top of the logo. Here is an example of what the output looks if the restriction is lifted.

** Add Image here **

### 2. **Using Both `config_left` and `config_right`**

When both `config_left` and `config_right` are used, and the bottom section has less than 9 lines, the printing occurs in the following manner:

- The logo is printed first followed by the bottom section.
- The left and right columns are printed together after the information for both has been gathered and aligned properly.

> **Note:** The left and right columns cannot be printed live because to align them correctly, finding the longest line in the left column is required. That is not possible without gathering all the information for left column first.

### 3. Bottom section contains more than 8 lines
all the information is collected and aligned first, and then everything is printed at once. This method helps prevent terminal scrolling issues on smaller heights. Although the total processing time remains the same, printing everything at once may give the perception of slower performance, as users need to wait until all information is gathered.

## **Logo Centering**

When the `centerlogo` parameter is enabled, the logo is centered based on the width of the bottom section and the available terminal width.

- If the longest line in bottom section is longer than the logo’s longest line, the logo will be centered relative to the `config_bottom` section. 

- However, if there isn't enough terminal width to display all the elements, the bottom section is restricted to the maximum length of the logo. This is based on the assumption that most users will place the majority of information in the left and right columns. Therefore, when space is limited, the program prioritizes displaying the left and right columns over the bottom section.