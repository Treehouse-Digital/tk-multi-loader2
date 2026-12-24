Custom fork of [shotgunsoftware/tk-multi-loader2](https://github.com/shotgunsoftware/tk-multi-loader2). Use by editing
[tk-config-default2:env/includes/app_locations.yml](https://github.com/shotgunsoftware/tk-config-default2/blob/master/env/includes/app_locations.yml)
to:

```yaml
apps.tk-multi-loader2.location:
  type: github_release
  organization: Treehouse-Digital
  repository: tk-multi-loader2
  version: 1.25.6-th.1.4.0
```

## Developing GUI

Currently this still uses PySide2:

```bash
# Setup venv
uv venv --python=3.9
uv pip install PySide2 'git+https://github.com/shotgunsoftware/tk-toolchain.git#egg=tk-toolchain'

# Running Designer app to edit .ui files
env LD_LIBRARY_PATH="$PWD"/.venv/lib/python3.9/site-packages/PySide2/Qt/lib .venv/bin/pyside2-designer resources/dialog.ui

# Building into .py files
 .venv/bin/tk-build-qt-resources -u .venv/bin/pyside2-uic -r .venv/bin/pyside2-rcc
```

----

[![Supported VFX Platform: CY2022 - CY2026](https://img.shields.io/badge/VFX_Reference_Platform-CY2022_|_CY2023_|_CY2024_|_CY2025_|_CY2026-blue)](http://www.vfxplatform.com/ "Supported VFX Reference Platform versions")
[![Supported Python versions: 3.9, 3.10, 3.11, 3.13](https://img.shields.io/badge/Python-3.9_|_3.10_|_3.11_|_3.13-blue?logo=python&logoColor=f5f5f5)](https://www.python.org/ "Supported Python versions")

[![Build Status](https://dev.azure.com/shotgun-ecosystem/Toolkit/_apis/build/status/Apps/tk-multi-loader2?branchName=master)](https://dev.azure.com/shotgun-ecosystem/Toolkit/_build/latest?definitionId=73&branchName=master)
[![codecov](https://codecov.io/gh/shotgunsoftware/tk-multi-loader2/branch/master/graph/badge.svg)](https://codecov.io/gh/shotgunsoftware/tk-multi-loader2)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg)](https://github.com/psf/black)

## Documentation
This repository is a part of the Flow Production Tracking Toolkit.

- For more information about this app and for release notes, *see the wiki section*.
- For general information and documentation, click here: https://help.autodesk.com/view/SGDEV/ENU/?contextId=SA_INTEGRATIONS_USER_GUIDE
- For information about Flow Production Tracking in general, click here: https://www.autodesk.com/products/flow-production-tracking/overview

## Using this app in your Setup
All the apps that are part of our standard app suite are pushed to our App Store.
This is where you typically go if you want to install an app into a project you are
working on. For an overview of all the Apps and Engines in the Toolkit App Store,
click here: https://help.autodesk.com/view/SGDEV/ENU/?contextId=PC_TOOLKIT_APPS

## Have a Question?
Don't hesitate to contact us at https://www.autodesk.com/support
