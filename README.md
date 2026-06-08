### Лабораторная работа9

### Tutorial
### 1.Создаем репозиторий lab09 и добавляем переменные

```
export GITHUB_USERNAME=Vita927
```
### 2.Переходим в нужную папку
```
cd ~/Vita927/workspace
mkdir -p projects/lab09
cd projects/lab09

```
### 3.Создаем CMakeLists.txt
```
cat > CMakeLists.txt <<'EOF'
cmake_minimum_required(VERSION 3.4)
project(print)

set(CMAKE_CXX_STANDARD 11)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

add_library(print STATIC sources/print.cpp)
include_directories(include)
EOF
```
### 4.Создаем CPackConfig.cmake
```
cat > CPackConfig.cmake <<'EOF'
include(InstallRequiredSystemLibraries)
set(CPACK_PACKAGE_NAME "print")
set(CPACK_PACKAGE_VERSION "0.1.0.0")
set(CPACK_PACKAGE_CONTACT "vita927@example.com")
include(CPack)
EOF

```
### 5.Создаем README.md
```
cat > README.md <<'EOF'
```
### 6.Создаем локальные папки и файлы и подключаем
```
Release management with CPack and GitHub Releases
EOF
echo 'include(CPackConfig.cmake)' >> CMakeLists.txt
mkdir -p include sources

cat > include/print.hpp <<'EOF'
void print(const char* text);
EOF

cat > sources/print.cpp <<'EOF'
void print(const char* text) {
    std::cout << text << std::endl;
}
EOF

```
### 7.Создаем пакет
```
rm -rf _build
cmake -H. -B_build -DCPACK_GENERATOR="TGZ"
cmake --build _build --target package
```

### 8.Отправляем на GitHub
```
git init
git add .
git commit -m "lab09: initial commit"
git remote add origin https://github.com/${GITHUB_USERNAME}/lab09.git
git branch -M master
git push -u origin master
```

### 9.Создаем тег и релиз
```
git tag v0.1.0.0
git push origin v0.1.0.0
gh auth login
gh release create v0.1.0.0 --title "libprint" --notes "my first release"
gh release upload v0.1.0.0 _build/*.tar.gz --clobber
```
### 10.Создан и настроен файл `.gitignore` для исключения
   - артефактов сборки (`_build/`, `_builds/`, `*.o`, `*.a` и др.)
   - пакетов CPack (`*.tar.gz`, `*.deb`, `*.rpm`)
   - временных файлов (`*.swp`, `*.un~`)
   - файлов, оставшихся от предыдущих лабораторных (`Dockerfile`, `hello_world.cpp`, `.travis.yml`, `demo/`)
### 11.Удаление файлов
```
   git rm Dockerfile hello_world.cpp .travis.yml
   git rm -rf demo
   git rm --cached _build _builds *.tar.gz *.deb
```
