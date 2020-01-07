* Business Data Model(BDM) defines the data type which is shared among processes, click [here](https://documentation.bonitasoft.com/bonita/7.10/define-business-data-model) to see how to define BDM in Bonita Studio.
* Business data is the real data we need during the working processes, click [here](https://documentation.bonitasoft.com/bonita/7.10/declare-business-variables) to see how to declare business variables.
And it has to be bind with a BDM. 
* The Bonita studio generates corresponding Java Classes to represent the models, and the data is persisted into the database automatically.
<br/>
 The BDM access control is only available in the enterprise edition<br/>
 Note: A BDM is defined at tenant level, a business object is instantiated at process/diagram level, not form/task level