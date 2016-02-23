Instead of using inline database queries it is recommended to store your CRUD operations (=create, read, update, delete) inside database models for each table or view or functionality group (i.e. a report model for specific reporting queries).
 
A model can be created through extending the database model “AbstractDatabaseModel”. You will first need to include the abstract model using the “uses” clause or you could add the “uses” clause in your main script and skip it inside the models (keep in mind that this will create an exception in case another script loads the model that did not include the abstract model prior).

    uses('de.moonbird.common.model.database.AbstractDatabaseModel');
    
    /**
     * Sample data model; just intended to show model functionality
     */
    class SampleModel extends AbstractDatabaseModel
    {
    
      /**
       * Sample saving function; simply returns true
       * @param $data
       * @return bool
       */
      public function save($data) {
        return TRUE;
      }
    
      /**
       * Return sample data array
       * @return bool|array
       */
      public function getAll() {
        return array('id' => 1, 'name' => 'Sample entry');
      }
    }