===What it is ?===
If you want to do treatments after an action, you will not be able to use the events of the form, because these are executed before those of the class.
A simple system has been put in place to solve this case.
These are the functions of user treatment.

===Description===
During the processing of the action by the class a method is invoked.
It makes a public procedure appeal in your form.
It transmits the id being processed.

'''You do not have to declare all the form side procedures, the class can work without them.'''

Currently, some exist.

===After create===
In the class :
   Private Sub TraitementApresCreation()
In your form :
   Public Sub piAfterBtnCreer()

===After delete===
In the class :
   Private Sub TraitementApresSuppression()
In your form :
   Public Sub piAfterDelete()

===Before save===
In the class :
   Private Function TraitementAvantEnregistrement() as boolean
In your form : 
   Public Function piBeforeUpdate() as boolean
Return False if the save is failed.

===After copy===
In the class :
   Private Sub TraitementApresCopy()
In your form : 
   Public Sub piAfterCopy()

