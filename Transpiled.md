KMUD converts [[MUDScript]] into NodeJS script such that your original script that may look something like:

![image](https://github.com/kristianoye/kmud/assets/9437527/f312a5f0-e1f3-4b0a-8f22-bcead6b0dd0f)

Into something like:

![image](https://github.com/kristianoye/kmud/assets/9437527/9e8e1d4d-fca2-4452-90e9-2c7f08d26244)

The compiled code does a number of things to try and protect the game against malicious or poorly written code:
* Code that would run indefinitely is terminated,
* Unresolved promises cause a runtime error,
* Instrumented code performs access checks on custom call stack.