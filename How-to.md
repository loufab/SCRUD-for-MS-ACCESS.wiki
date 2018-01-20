## I want to customize the messages of the tiptext of the buttons.
Open the class,
Go to the Form set property,
Change every text in ctrl.ControlTipText.

## I do not want a control of my form to be locked.
Open your form in create mode.
Select your control,
Got to Tag property,
Add **NOLOCK** directive.

## How to add authentification option in an action.
Open the class,
Go to the action, btnEnregistrer_Click for example.
Add this lines after the `On error Goto errsub` instruction.
`        If Not isAuthentifie Then`
           `Authentification`
            `If Not isAuthentifie Then Exit Sub`
        `End If`

## I want to be able to permanently lock some records.
Add a YES/NO column in your source table, (The name does not matter).
Add the linked control.
On Current form event add this instruction.
`   mButtonNav.fVerrouiller = Me.MyLockControl.value`
When the user has chosen true, the record will be locked.
Only an action on the value can make the form again editable.   

## I want to invoke an action programmatically and / or from outside the form.
Inside
`mbuttonNav.Creer`
Outside
`form_fadherent.mbuttonnav.Creer`

Creer = Create = Press on New button.
Modifier = Update = Press on Update button.
Enregistrer = Save = Press on Save button.
Verrouiller = Lock all control (EXCEPT NOLOCK directive)