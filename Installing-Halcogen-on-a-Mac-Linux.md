# Wine with Halcogen

Follow the steps created by our friend Richard: https://richarthurs.com/2017/02/11/running-halcogen-on-mac-or-linux-with-wine/

If you encounter the error “Failed to open an empty document” after initializing Halcogen.exe using winestaging, do:
Reinstall XQuartz
Uninstall Halcogen.exe using wine staging (wine uninstall.exe)
Run “wine HALCoGen-04.07.01-installer.exe” in XQuartz and say yes to all the dependencies it wants to install (e.g. Wine Mono).