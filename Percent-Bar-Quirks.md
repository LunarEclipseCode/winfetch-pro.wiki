Since the bar alignment process uses regex to detect patterns rather than specific function names, any future functions that utilize `get_level_info` will be automatically aligned as well. 

<p align="center">
  <img src="https://github.com/LunarEclipseCode/winfetch-pro/blob/master/images/winfetch-bar-mix-match.png" alt="bar-mix-match">
</p>

Since the `altbar` is essentially a colorbar, it appears completely white in `stripansi` mode. Therefore, all altbars will automatically be converted to regular text bars when stripansi mode is enabled.

<p align="center">
  <img src="https://github.com/LunarEclipseCode/winfetch-pro/blob/master/images/winfetch-pro-stripansi.png" alt="stripansi">
</p>