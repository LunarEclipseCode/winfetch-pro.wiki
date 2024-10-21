When the `centerlogo` parameter is enabled, the logo is centered based on the width of the bottom section and the available terminal width.

- If the longest line in bottom section is longer than the logo’s longest line, the logo will be centered relative to the `config_bottom` section. 

<p align="center">
  <img src="https://github.com/LunarEclipseCode/winfetch-pro/blob/master/images/center-logo-demo.png" alt="center-logo-demo">
</p>

- However, if there isn't enough terminal width to display all the elements, the bottom section is restricted to the maximum length of the logo. This is based on the assumption that most users will place the majority of information in the left and right columns. Therefore, when space is limited, the program prioritizes displaying the left and right columns over the bottom section.

<p align="center">
  <img src="https://github.com/LunarEclipseCode/winfetch-pro/blob/master/images/center-logo-cutoff.png" alt="center-logo-cutoff">
</p>
