Growth_Cone_Visualizer is a program that visualizes "Growth Cones diagram". It is programmed with the ImageJ software and it is presented in the form of  an interactive graphical interface.

The principal graphical interface looks like this:

![IG_Growth_Cone_Diagram](https://user-images.githubusercontent.com/89924862/139087779-9956f564-d964-4337-b6d6-19d0a5e037f4.png)

- Button ?: is the help software program (an url macro).

- Button d: represents the variables menu options.

- Button b: represents the main program of Draw Growth Cone
  Diagram.

By activating the "d" button by clicking on the right button of the mouse, we will have a window menu (as shown below) allowing the choice of plotting the baseline, the choice of the display color of the output image (image in RGB color or in grayscale, also the choice of the nature of the palette colors.

This interface allows the user to choose the program parameters (global variables). By default these variables are initialized. It also makes it possible to offer the possibility of choosing these own values ​​if one wishes it (like the wish of a color palette given in the list proposed by Look Up Tables (LUT) of ImageJ).

Another button of this graphical interface gives the possibility to choose the sampling mode of the chosen LUT table.

![visualized Screenshot from 2021-10-28 08-11-42](https://user-images.githubusercontent.com/89924862/139315791-6331617b-c5e8-46a9-a50d-7bbe1d2d9a32.png)

![Screenshot from 2021-10-29 08-51-06_dMacro_ModeNlinear_GlasbeyInverted_](https://user-images.githubusercontent.com/89924862/139389471-8da773f6-dca4-458a-a3db-d1ee7cf69ab3.png)

It also offers the choice of the palette color such as the RGB table in LUT_RGB, LUT_RGB_Mode_Linear or nonlinear mode.

By activating the macro "b" located on the ImageJ taskbar, we obtain these results as indicated below

1/Result in RGB LookUpTable Mode:

![RGB LookTable Screenshot from 2021-10-28 08-18-24](https://user-images.githubusercontent.com/89924862/139306525-101454cc-1162-4e87-b1db-24d8913bb69b.png)

2/ Mode RGB LookTable with linear sampling:

![RGB Linear Mode Screenshot from 2021-10-28 08-19-31](https://user-images.githubusercontent.com/89924862/139310204-57c78d3c-4c1b-40e5-a7a9-03dc557a14a2.png)

3/ Mode RGB LookTable with nonlinear sampling:

![RGB_LUT_Mode Non linear Screenshot from 2021-10-28 08-20-40 (copy)](https://user-images.githubusercontent.com/89924862/139310424-ca164876-5386-4ddd-9051-a6169e73fab5.png)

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











