Growth_Cone_Visualizer is a program that visualizes "Growth Cones diagram". It is programmed with the ImageJ software and it is presented in the form of  an interactive graphical interface.

Growth Cone Visualizer Software is an imageJ-marco plugin that analyzes the morphological variability of neuronal growth cones.

In a biological context, neuronal growth cones are located at the end of axons. These highly mobile structures will navigate the nervous system under the control of external stimuli such as guide molecules to find their biological targets and form functional synapses.

The shape of the growth cone is highly dynamic to allow for growth, pause, and reversal events that occur in the axonal direction.

Indeed, this tool was developed to measure variations in the morphology of growth cones following various disturbances such as genetic mutations, exposure to external stimuli or to drugs.

GC-Visualizer is represented by three buttons (3 macros) in the imageJ taskbar, namely the: ?, d, b buttons as indicated by the following figure (Principal Graphical Interface of ImageJ):

![IG_Growth_Cone_Diagram](https://user-images.githubusercontent.com/89924862/139087779-9956f564-d964-4337-b6d6-19d0a5e037f4.png)

- Button ?: is the help software program (an url macro).

- Button d: represents the variables menu options.

- Button b: represents the main program of Draw Growth Cone
  Diagram.

By activating the "d" button (clicking on the right mouse button), we will have a window menu (as shown below) allowing the choice of plotting the baseline, the choice of the output image display color (image in RGB color or in grayscale), also the choice of the nature of the palette colors. The chosen color palette can be sampled linearly, affine or nonlinear (parabolic) in RGB mode. 

In the same way, the button b allows the user to choose the program parameters (global variables). By default these variables are initialized. It also makes it possible to offer the possibility of choosing these own values ​​if one wishes it (like the wish of a color palette given in the list proposed by Look Up Table (LUT) of ImageJ.

To see the scale of the chosen color palette (spectrum), just do the following command: ImageJ → Image → Look Up Table → then choose the palette's name. 

![visualized Screenshot from 2021-10-28 08-11-42](https://user-images.githubusercontent.com/89924862/139315791-6331617b-c5e8-46a9-a50d-7bbe1d2d9a32.png)

![Screenshot from 2021-10-29 08-51-06_dMacro_ModeNlinear_GlasbeyInverted_](https://user-images.githubusercontent.com/89924862/139389471-8da773f6-dca4-458a-a3db-d1ee7cf69ab3.png)

Remark: It also offers the choice of the palette color such as the RGB table in LUT_RGB, LUT_RGB_Mode_Linear or nonlinear mode.

By activating the macro "b" located on the ImageJ taskbar, we obtain these results as indicated below:

1/Result in Grayscale (Default) Look Up Table Mode:

![DefaultColor_3ROI_Screenshot from 2021-11-17 13-39-06](https://user-images.githubusercontent.com/89924862/142203146-29e6d027-b033-4492-8963-897e04486461.png)

2/ Mode RGB LookTable with linear sampling:

![LinearMode_3ROI_Screenshot from 2021-11-17](https://user-images.githubusercontent.com/89924862/142206872-4a798a41-2311-4245-b24a-3798ff22233b.png)

3/ Mode RGB LookTable with nonlinear sampling:

![Non-Linear-Mode_RGB_Color_3ROI_Screenshot from 2021-11-17 13-39-06](https://user-images.githubusercontent.com/89924862/142207361-88eb0cf6-d03d-43f5-a8fe-872df0acc3ef.png)


Remark:

Below we give some links indicating the main program and the selected contour data (ROI) on the Tulip image. These data are files in compressed format (* .zip) and can be downloaded

[draw_growth_cone_diagram.ijm: main program](https://dev.mri.cnrs.fr/attachments/download/2477/draw_growth_cone_diagram.ijm)

https://dev.mri.cnrs.fr/attachments/download/2478/RoiSet1.zip

https://dev.mri.cnrs.fr/attachments/download/2479/RoiSet2.zip

https://dev.mri.cnrs.fr/attachments/download/2480/RoiSet3.zip

https://dev.mri.cnrs.fr/attachments/download/2481/RoiSet4.zip

https://dev.mri.cnrs.fr/attachments/download/2482/RoiSet5.zip

https://dev.mri.cnrs.fr/attachments/download/2483/RoiSet6.zip

We also give the the obtained results for different color palette:

-RGB 12 colors:

![Res_Tulipe_12Color_Screenshot from 2021-11-03 17-49-45](https://user-images.githubusercontent.com/89924862/140169892-d3e5a8d4-309d-4b74-ac88-e921435bd557.png)

-RGB LUT color:

![RGB LUT Table Screenshot from 2021-11-03 20-35-19](https://user-images.githubusercontent.com/89924862/140182870-e2e06027-736e-4c80-9745-ea233e86f45a.png)

-RGB color table with a linear sampling of RGB LUT table:

![Tulipe_Linear_RGB_LUT](https://user-images.githubusercontent.com/89924862/140162844-fe020ae9-4715-4b57-bf45-c838b06aad3e.png)

-RGB color table with a non-linear sampling of the RGB LUT table:

![LUT_non-lineaire  021-11-04 07-46-26](https://user-images.githubusercontent.com/89924862/140269917-472cfa8a-dec8-4f9f-988f-284e5eff169d.png)

### Conclusion:

1/ we notice that the number of outlines of the detected ROIs depends on the sampling of the Look Up Table and the number of the interest ROIs for a given image.

2/ Note also that the linear sampling mode remains valid for sets of ROIs whose value or number is quite low.











