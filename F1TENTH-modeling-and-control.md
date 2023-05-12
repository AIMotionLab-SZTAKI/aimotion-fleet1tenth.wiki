# Dynamic model of the F1TENTH vehicle
The F1TENTH vehicles of the lab have been modeled as a dynamic single-track model, complemented with a linear tire model and a custom drivetrain model. The model is described by the following equations:

<img align="center" src="https://user-images.githubusercontent.com/65981382/203742074-1b82b5b4-fdec-421d-a663-1028efae195b.png" width="400" /><img align="center" src="https://user-images.githubusercontent.com/65981382/203742171-12722ccf-3b18-4f6a-aad0-1a67d84f718f.png" width="500" />

Where the model parameters are:

<p align="center">
  <img  src="https://user-images.githubusercontent.com/65981382/203745719-36358b0d-df0d-455a-9dae-dc325a7345de.png">
</p>

Further information about the construction of the model and estimation of the parameters can be found in [Kristóf Floch. “Model-based motion control of the F1TENTH autonomous electrical
vehicle”. BSc Thesis. Budapest University of Technology of Economics, 2022.](https://sztakimtahu-my.sharepoint.com/:b:/g/personal/flochkristof_sztaki_hu/Edp2bryofiFMjcDlLG2qkWQBkmBxWj6eTtPQMLaZchni1w?e=YRlo7X)

# Path-following control
Based on the obtained vehicle model, a discrete-time LPV-LQR controller has been designed for the cars, that provide accurate trajectory tracking. The implementations of the control algorithms are located in the `aimotion-f1tenth-system/src/control` directory. The theoretical background of the path following control is also outlined in the reviously mentioned [BSc thesis](https://sztakimtahu-my.sharepoint.com/:b:/g/personal/flochkristof_sztaki_hu/Edp2bryofiFMjcDlLG2qkWQBkmBxWj6eTtPQMLaZchni1w?e=YRlo7X).

