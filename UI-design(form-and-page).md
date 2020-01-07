* The UI designer is a Wysiwyg(what you see is what you get) development environment.
* When creating a form to request some data from user, we can bind the button(Disabled attribute) property to $form.$invalid. $form is the Angular JS form object.
* A modal container is used to create a pop-in window. To open this window we can just set the action of a button to "Open modal".






* Context: It is an External API that provides references to all business variables and documents in the process instance. * To retrieve a business variable instance, create an External API variable with value ../{{context.myBusinessData_ref.link}}.

* To display a list of documents on the form, click [here](https://documentation.bonitasoft.com/bonita/7.9/list-of-documents) to see the full tutorial, we have to use a container first to include the collection of the documents. And context.attachment_ref is the collection, and $item is the document we need to input in the file viewer panel.