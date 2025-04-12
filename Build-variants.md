### TIPS: add env to skip cached
`ARTIFACT_IGNORE_CACHE=yes`

### Build Adakta SMARC - minimal Debian without desktop and edge kernel
```
./compile.sh build BOARD=adakta-smarc-r1 BRANCH=edge BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no RELEASE=bookworm
./compile.sh build BOARD=adakta-smarc-r2 BRANCH=edge BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no RELEASE=bookworm
```

### Build Adakta SMARC rev1/rev2 - minimal Debian without desktop and current kernel
```
./compile.sh build BOARD=adakta-smarc-r1 BRANCH=current BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no RELEASE=bookworm
./compile.sh build BOARD=adakta-smarc-r2 BRANCH=current BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no RELEASE=bookworm
```

### Build Adakta SMARC rev1/rev2 - minimal Debian without desktop and kernel 6.1
```
./compile.sh build BOARD=adakta-smarc-r1 BRANCH=vendor BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no RELEASE=bookworm
./compile.sh build BOARD=adakta-smarc-r2 BRANCH=vendor BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no RELEASE=bookworm
```

### Build Adakta AD - minimal Debian without desktop and kernel 6.1
```
./compile.sh build BOARD=adakta-ad BRANCH=vendor BUILD_DESKTOP=no BUILD_MINIMAL=yes KERNEL_CONFIGURE=no RELEASE=bookworm
```

### Build Adakta SMARC rev1/rev2 - full desktop Ubuntu 22.04 LTS and edge kernel
```
./compile.sh build BOARD=adakta-smarc-r1 BRANCH=edge BUILD_DESKTOP=yes BUILD_MINIMAL=no DESKTOP_APPGROUPS_SELECTED='browsers desktop_tools editors internet multimedia' DESKTOP_ENVIRONMENT=cinnamon DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base KERNEL_CONFIGURE=no RELEASE=jammy
./compile.sh build BOARD=adakta-smarc-r2 BRANCH=edge BUILD_DESKTOP=yes BUILD_MINIMAL=no DESKTOP_APPGROUPS_SELECTED='browsers desktop_tools editors internet multimedia' DESKTOP_ENVIRONMENT=cinnamon DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base KERNEL_CONFIGURE=no RELEASE=jammy
```

### Build Adakta SMARC rev1/rev2 - full desktop Ubuntu 22.04 LTS and kernel 6.1
```
./compile.sh build BOARD=adakta-smarc-r1 BRANCH=vendor BUILD_DESKTOP=yes BUILD_MINIMAL=no DESKTOP_APPGROUPS_SELECTED='browsers desktop_tools editors internet multimedia' DESKTOP_ENVIRONMENT=cinnamon DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base KERNEL_CONFIGURE=no RELEASE=jammy
./compile.sh build BOARD=adakta-smarc-r2 BRANCH=vendor BUILD_DESKTOP=yes BUILD_MINIMAL=no DESKTOP_APPGROUPS_SELECTED='browsers desktop_tools editors internet multimedia' DESKTOP_ENVIRONMENT=cinnamon DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base KERNEL_CONFIGURE=no RELEASE=jammy
```

### Build Adakta AD - full desktop Ubuntu 22.04 LTS and kernel 6.1
```
./compile.sh build BOARD=adakta-ad BRANCH=vendor BUILD_DESKTOP=yes BUILD_MINIMAL=no DESKTOP_APPGROUPS_SELECTED='browsers desktop_tools editors internet multimedia' DESKTOP_ENVIRONMENT=cinnamon DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base KERNEL_CONFIGURE=no RELEASE=jammy
```