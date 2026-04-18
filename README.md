```
This is C++ Template Repositories use onli VS CODE
S T E P 1 _________________________________________
DOWNLOAD - https://cmake.org/
DOWNLOAD - https://github.com/ninja-build/ninja
DOWNLOAD - https://github.com/llvm/llvm-project

cmd -> winget install kitware.cmake       |
       winget install llvm.llvm           | <----------IF YOU INSTALL USE CMD -> SKIP 1,2,3,4,5,6
       winget install ninja-build.ninja   |

1) win + r
2) sysdm.cpl
3) additionally
4) environment variables
5) environment variables USERS  -> PATH -> CHANGED
6) Specify the paths -> C:\Program Files\llvm\bin
                     -> C:\Program Files\ninja

S T E P 2 ------------------------------------

CREATE new_cpp.bat

@echo off
set /p folder="Enter new project name: "
mkdir %folder%
cd %folder%

echo [1/3] Downloading template...
:: Мы используем git clone, но удаляем историю git шаблона, чтобы начать с чистого листа
git clone --depth=1 https://github.com/ВАШ_ЛОГИН/cpp-clang-template.git .
rd /s /q .git

echo [2/3] Initializing new git...
git init

echo [3/3] Opening in VS Code...
code .

echo Done! Happy coding.
pause

S T E P 3 --------------------------------------

WIN + R 
CMD 
new_cpp.bat


```


