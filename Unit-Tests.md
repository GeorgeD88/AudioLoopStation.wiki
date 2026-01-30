There is a basic test runner that helps you test your code in isolation. The test runner is in TestRunner.cpp inside the Tests directory. 

Build the test target (Xcode generator):
```bash
cmake --build build/xcode --config Debug --target AudioLoopStation_Tests
```

Run the tests:
```bash
./build/xcode/AudioLoopStation_Tests_artefacts/Debug/AudioLoopStation_Tests
```

Alternatively:
- In Xcode, pick the `AudioLoopStation_Tests` scheme and Run.
