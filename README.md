# My CAD

Make things in 3D on your own PC, with exact sizes and a history you can go back into. For Windows 10 and 11, 64-bit. Free.

### [Download My CAD](https://github.com/Sheildor/my-cad/releases/download/installer/My-CAD-Setup.exe)

![My CAD with the example part open](my-cad.png)

## Installing it
1. Click the download above and open **My-CAD-Setup.exe**. Your browser may ask whether to keep the file: keep it.
2. Windows shows a blue window, "Windows protected your PC", because this program has no paid signature. Click **More info**, then **Run anyway**.
3. Click **Install**. It needs about 550 MB, goes on your account only, and doesn't need an administrator.

If Windows says that **Smart App Control** blocked it and there is no "Run anyway", that PC only allows programs with a paid signature, and My CAD can't run on it as long as Smart App Control is on.

## New versions
My CAD looks for them by itself. When there is one, a green line above your design says so. Click **Update**, then **Restart now**, and your design opens again. Your files stay as they are.
You can also look yourself with **Help > Look for updates**, or turn the looking off in the preferences.

## What it does
- **Sketches**: rectangles, circles, slots, polygons, lines, arcs and smooth curves, with dimensions and rules like parallel, equal and tangent. Trim and offset too.
- **Parts**: extrude, revolve, holes, fillets, chamfers, shells, patterns and mirrors. Change any step later and the rest follows.
- **Assemblies** with joints that move, and a check for parts that run into each other.
- **Holes for real screws**, and the hardware that goes in: bolts, nuts, washers, wood screws, heat-set inserts, bearings, magnets and hinges.
- **Boards, tubes and frames** in the sizes that stores sell.
- **Materials and colors** for anything you build, with weight and cost.
- **Plans**: drawings with sizes, cut lists and build steps as a PDF, life-size templates, and DXF or SVG for a laser or CNC.
- **3D printing**: 3MF, STL and STEP files, or straight to Bambu Studio. Too big for the plate? It cuts the part into pieces that line up with pins.
- Millimeters, centimeters or inches, also as fractions.

New to 3D? **Help > Tutorial** walks you through your first part in about five minutes. **View > Simple mode** keeps just the basics on the screen. Rest the mouse on any button to see how it works.

## Good to know
- Your designs are ordinary files on your own PC. My CAD sends nothing anywhere: it only reads this page to see whether there is a new version.
- To remove it: Windows Settings > Apps > My CAD > Uninstall. Your designs stay.
- Something wrong? Write it under [Issues](https://github.com/Sheildor/my-cad/issues), with what you did just before. The file `mycad.log` in the folder `.mycad` in your user folder often says more.

My CAD stands on Open CASCADE Technology, VTK, Qt, Python and NumPy. Their licenses come with the program, in its folder "licenses".
