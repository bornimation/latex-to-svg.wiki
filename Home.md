This program runs on Linux only. This program takes a tex equation as input and produces an svg file of the equation using LaTeX. Type your equation below as you type in a LaTeX compiler. The scale factor (non zero integers) scales your svg file by the input given. Typical values for scale input are 1(no scaling),10,100. The output will be written in output.svg file.

* Equation with no scaling.
 ![](https://github.com/bornimation/latex-to-svg/blob/master/output1.svg)
* Equation with 10x scaling.
 https://github.com/bornimation/latex-to-svg/blob/master/output10.svg
* Equation with 100x scaling.
 https://github.com/bornimation/latex-to-svg/blob/master/output100.svg


if you want to use the svg files in blender (for which I made this program for), you should use scaling.
# Install required packages
* install texlive : sudo apt install texlive --full.
* install pdftocairo : sudo apt install poppler-utils.
* install PIL : pip install Pillow. (required to scale)
* install rsvg convert : apt-get install librsvg2-bin.(required to scale)
