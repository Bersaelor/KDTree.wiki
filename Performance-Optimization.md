Welcome to the KDTree wiki!

To check whether a new method takes particularly long to compile run:
```
xcodebuild -project Example/Pods/Pods.xcodeproj/ -scheme KDTree-iOS clean build OTHER_SWIFT_FLAGS="-Xfrontend -debug-time-function-bodies" | grep "[0-9][0-9]\.[0-9]*ms" | sort -nr > culprits.txt
```