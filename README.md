# My CAD

Make things in 3D on your own PC, with exact sizes and a history you can go back into. For Windows 10 and 11, 64-bit. Free.

### [Download My CAD](https://github.com/Sheildor/my-cad/releases/download/installer/My-CAD-Setup.exe)

![My CAD with three designs open in tabs](my-cad.png)

## Installing it
1. Click the download above and open **My-CAD-Setup.exe**. Your browser may ask whether to keep the file: keep it.
2. Windows shows a blue window, "Windows protected your PC", because this program has no paid signature. Click **More info**, then **Run anyway**.
3. Click **Install**. It needs about 500 MB, goes on your account only, and doesn't need an administrator.

If Windows says that **Smart App Control** blocked it and there is no "Run anyway", that PC only allows programs with a paid signature, and My CAD can't run on it as long as Smart App Control is on.

## New versions
My CAD looks for them by itself. When there is one, a green line above your design says so. Click **Update**, then **Restart now**, and your design opens again. Your files stay as they are.
You can also look yourself with **Help > Look for updates**, or turn the looking off in the preferences.
Every version is signed, and My CAD takes nothing without that signature.

## What it does
- **Sketches**: rectangles, circles, slots, polygons, ellipses, lines, arcs and smooth curves, with dimensions and rules like parallel, equal, tangent and symmetric. Trim, extend, offset, mirror and repeat them, or put a photo behind and draw over it.
- **Parts**: extrude, revolve, sweep, loft, springs, ribs, holes, fillets, chamfers, shells, patterns and mirrors. Scale a part, or make its ends round, sloped or domed. Change any step later and the rest follows.
- **Surfaces** for shapes that sweep and loft can't make: blend and trim them, then close them up to a solid or give them a thickness.
- **Scans and meshes**: an STL or a point cloud becomes a part with real faces, edges and radii that you can change, or lines and arcs in a sketch.
- **Text and logos** in any font on your PC or from an SVG file, standing out or cut in, on flat sides and around round ones.
- **Threads and lids** that you can print: screws, nuts and jar lids, lids that snap on or turn on, and a test piece that shows how much room your printer needs.
- **Assemblies** with joints that move, and a check for parts that run into each other.
- **Moving machines**: gears, racks, belts, screws and cranks that drive each other.
- **Holes for real screws**, and the hardware that goes in: bolts, nuts, washers, wood screws, heat-set inserts, bearings, magnets and hinges.
- **Boards, tubes and frames** in the sizes that stores sell, with **wood joints** like dovetails, tenons and finger joints cut into both boards.
- **Sheet metal** with bends and hems, laid out flat for a laser cutter.
- **Materials and colors** for anything you build, with weight and cost.
- **A strength check** that shows where a part gives first and how far it bends. It can't prove that something is safe.
- **Real objects** to design around, like phones, cards, mugs and cans, and a tool that makes card slots.
- **Plans**: drawings with sizes, cut lists and build steps as a PDF, life-size templates, and DXF or SVG for a laser or CNC.
- **3D printing**: 3MF, STL and STEP files, or straight to Bambu Studio. Too big for the plate? It cuts the part into pieces that line up with pins. Bars and handles can get an underside that prints without support.
- **Files from other programs**: STEP files open as parts you can change. Build around STL, 3MF and OBJ files, and take outlines from DXF and SVG.
- **Arrows**: drag a size right in the picture, and see what comes out before you press OK.
- **Tabs**: all your designs in one window, and any of them on your second screen.
- **AI, if you want it**: connect Claude, ChatGPT's app for Windows, Google Antigravity, Grok Build and others, say what you need, and watch them build or change it right in your window. For an AI in the browser or on your phone there is copy and paste. It's off until you connect one (Help > Connect an AI).
- Millimeters, centimeters or inches, also as fractions.

![An edge gets round before you press OK, and an arrow drags its radius](arrows.png)

![A rough mesh becomes a part with real faces, and then a hole gets another radius](scan.png)

New to 3D? **Help > Tutorial** walks you through your first part in about five minutes. **View > Simple mode** keeps just the basics on the screen. Rest the mouse on any button to see how it works.

## Good to know
- Your designs are ordinary files on your own PC. My CAD sends nothing anywhere: it only reads this page to see whether there is a new version. Only when you connect an AI, what that AI looks at goes to the company that runs it.
- To remove it: Windows Settings > Apps > My CAD > Uninstall. Your designs stay. If an AI is connected, first click **Disconnect** next to it under Help > Connect an AI, or that app goes on looking for My CAD. In Claude, take it out under Extensions in its settings.
- It's free and comes without any warranty. Check sizes and strength yourself before you build something that has to hold.
- STEP files, and the solids inside of designs from other people, are read by a small helper that Windows keeps locked up. No program is perfectly safe, though, so open files from people you know.
- Something wrong? Write it under [Issues](https://github.com/Sheildor/my-cad/issues), with what you did just before. Everyone can read that. The file `mycad.log` in the folder `.mycad` in your user folder often says more. Look through it before you post it: names of your files and folders can be in there.
- Want to compare your download? GitHub shows the SHA-256 of the installer on [its own page](https://github.com/Sheildor/my-cad/releases/tag/installer).

My CAD stands on Open CASCADE Technology, VTK, Qt, Python and NumPy. Their licenses come with the program, in its folder "licenses".
