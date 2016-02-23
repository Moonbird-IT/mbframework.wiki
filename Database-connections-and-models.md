### Database connections

To create a database connection, use the static class “ConnectionBuilder” (which will use the “Connection” class representing a factory to create and return the required specific database class). The connection can be created with one of the following methods:
 
    $connection= ConnectionBuilder::fromDatabaseIni('dbident');
 
(which will use the “url” parameter for section “dbident” from file “etc/prod/database.ini”).

Alternatively you may pass in the URL instead of using the reference to the database.ini entry:
 
    $connection= ConnectionBuilder::fromUrl("mssql://hostname/db?user=pass");

### Using database models

Instead of using inline database queries it is recommended to store your CRUD operations (=create, read, update, delete) inside database models for each table or view or functionality group (i.e. a report model for specific reporting queries).
 
A model can be created through extending the database model “AbstractDatabaseModel”. You will first need to include the abstract model using the “uses” clause or you could add the “uses” clause in your main script and skip it inside the models (keep in mind that this will create an exception in case another script loads the model that did not include the abstract model prior).

    uses('de.moonbird.common.model.database.AbstractDatabaseModel');
    
    class SampleModel extends AbstractDatabaseModel
    {
    
      /**
       * Sample saving function
       * @param array $data
       * @return bool
       */
      public function save($data) {
        return $this->connection->execute(sprintf('INSERT INTO sample VALUES (%d, %d)', $data['id'], $data['name']));
      }
    
      /**
       * Return sample data array
       * @return bool|array
       */
      public function getAll() {
        return $this->connection->select('SELECT * FROM sample');
      }
    }

The constructor of the AbstractDatabaseModel awaits to receive a database connection which will be available as:

    $this->connection

inside the model.

When creating an instance of a model, you'd simply create it using the _ConnectionBuilder_ class that will create the appropriate connection as described in the section before:

    $sampleModel= new SampleModel(ConnectionBuilder::fromDatabaseIni('sampledb'));
    $sampleModel->save(array('id' => '1', 'name' => 'Test')); 