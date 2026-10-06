**git:**
- git status
- git add .
- git commit -m "text"
- git push

**branch:**
get checkout -b midi-reader

**Build:**
- cd build
- cmake .. -DCMAKE_POLICY_VERSION_MINIMUM=3.5
- cmake --build . --parallel 8 

Run ./merik

**Reset:**
- rm -rf build
- mkdir build
- cd build

**Switch branch:**
- git switch main