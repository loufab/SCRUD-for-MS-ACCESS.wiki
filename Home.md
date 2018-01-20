Welcome to the SCRUD-for-MS-ACCESS wiki!

# Installation
Download cBoutonNav.cls and pButtonNavUtilisies.bas in your VBE (Visual Basic Editor).

## Action Buttons 
Open your form and open the **Header Section **of the form.
Create the necessary buttons with the following names.
Control / Name
* Create / btnCreer
* Modify / btnModifier
* Delete / btnSupprimer
* Save / btnEnregistrer
* Copy / btnCopier
* Undo / btnAnnuler
* Previous / btnPrecedent
* Next / btnSuivant
* Close / btnFermer
* Search List / LmRechercher

## The Search List
The Search List is a drop down list whose source is composed of a query.
The first column must be the ID of the same table of the form.
Use the Columns Width propertyto hide this Id column.

## In VBA Class code of the form.
Declare the class on top of the form module.

`Dim mButtonNav As cBoutonNav`

Initialize the class in the form_open event.

`Private Sub Form_Open(Cancel As Integer)`
`' class instance`
`Set mButtonNav = CreateSCRUD()`

`' set the properties class`
`Set mButtonNav.Form = Me`
`mButtonNav.IdFieldName = "Id_Adherent"`
`mButtonNav.DefaultControlName = "Nom"`
`End Sub`

Close the class when the form is closed

`Private Sub Form_Close()`
`Set mButtonNav = Nothing  `
`End Sub`

It's the minimal configuration to use the class in its basic use.

