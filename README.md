# 🧮 FunCulator

An all-in-one calculator app with a pixel-art look, written in Java Swing.

It opens on a loading screen, asks for a login, then shows a menu of eight small calculators, from a basic four-function calculator to number base conversion and shapes.

Made by James Cedric Baisus, Les Paul Ranalan, Mark Andrew and Anvin Tom.

![FunCulator](https://github.com/shadowisf/PixelCalculator/assets/97739695/f1be0274-e259-498c-a1fc-04e66e70832f)

<br>

## What it does

**Start → Login → Menu.** Click **START** on the loading screen and log in (username `admin`, password `admin`). The menu then opens each calculator, and every calculator has a **BACK** button to return to it. **LOGOUT** goes back to the login screen.

| Calculator           | What it does                                                                                     |
| -------------------- | ------------------------------------------------------------------------------------------------ |
| **Basic calculator** | Add, subtract, multiply and divide, with a keypad, **Delete** and **Clear**                      |
| **Conversion**       | Convert between binary, octal, decimal and hexadecimal                                           |
| **Average**          | Average of a list of grades separated by spaces                                                  |
| **Min and max**      | The smallest and largest of three whole numbers                                                  |
| **Odd or even**      | Whether a whole number is odd or even                                                            |
| **Factorial**        | The factorial of a whole number                                                                  |
| **Fibonacci**        | The Fibonacci sequence, up to the number of terms entered                                        |
| **Shapes**           | Area, perimeter and volume for a square, circle, rectangle and triangle                          |

> Some answers are wrong, mainly in **Shapes**, which mixes up 2D and 3D formulas (the square's "area" is a cube's surface area, for example). Large inputs to Factorial and Fibonacci overflow. Treat the results as a class project, not a reference.

<br>

## Tech stack

| Part | What                                                    |
| ---- | ------------------------------------------------------- |
| App  | Java (Java SE 17), Swing, no libraries                  |
| Font | Pixel Digivolve (not included; install it for the intended look) |
| IDE  | Eclipse project files included; also runs in VS Code    |

```
FunCulator/
├─ src/calculator/
│  ├─ Loading.java        # start screen (run this)
│  ├─ Login.java          # login screen
│  ├─ Menu.java           # calculator menu
│  ├─ BasicCal.java
│  ├─ Conversion.java
│  ├─ Avg.java
│  ├─ Min_and_Max.java
│  ├─ OddorEven.java
│  ├─ Factorial.java
│  ├─ Fibonacci.java
│  ├─ Area.java           # shapes
│  ├─ *.png, *.gif        # backgrounds, titles and the loading animation
│  └─ UI Designs/         # design mock-ups
└─ bin/                   # compiled classes and copied images (Eclipse output)
```

Each screen is its own class with a `main` method that opens its own window, so any screen can be started on its own. Images are loaded from the classpath (`/calculator/...`).

The login is only a welcome screen: the username and password are written in `Login.java`, and running `Menu.java` skips it.

<br>

## Running it locally

Requires a **JDK 17** or newer. Install the **Pixel Digivolve** font first if you have it; without it Java falls back to a default font. The windows are laid out for a 1920 × 1080 screen.

**VS Code:** open the repository folder with the Java extensions installed, open `src/calculator/Loading.java` and click **Run**. To skip the loading and login screens, run `Menu.java` instead.

**Eclipse:** import the folder as an existing project and run `Loading`.

**Command line**, from the repository root (the images are already in `bin`):

```bash
javac -d bin src/calculator/*.java
java -cp bin calculator.Loading
```
