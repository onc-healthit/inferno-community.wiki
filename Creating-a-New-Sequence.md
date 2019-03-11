The tests Inferno runs are determined by "modules". These modules are defined by files in the lib/app/modules directory. Each module contains some metadata as well as a collection of test sets. Each test set represents a collection of test groups, and each test group represents a collection of sequences. 

A sequence represents some aspect of the API you want to test and is comprised of smaller "tests". For example, the Conformance Statement sequence is meant to test if the specified server is able to supply a properly formatted conformance statement. It does this by checking the result of a series of assertions. 

## Creating a Sequence File
Each sequence derives from the SequenceBase class which provides properties and functionality needed to run the sequence. 

| Property | Description |
| --- | --- |
| title | What appears at the top of each sequence. |
| description | A short description of the sequence. Appears directly underneath the title. |
| details | An optional detailed description of a sequence. This will appear under the "Overview" tab in the sequence if provided. |
| test_id_prefix | A unique identifier for the sequence. |
| requires | List of variables from the testing instance that are needed to run the sequence. They will appear as inputs in a modal popup after trying to run the sequence. |
| defines | List of variables that this sequence provides values for. These are effectively outputs of the sequence that gets saved to the testing instance. |
| optional | If specified, makes the sequence not count against the overall result of the test group. |
| show_uris | If specified, shows the launch and redirect URI's in the modal popup when run. |

You can also extend sequences to create child sequences. Child sequences will contain all the tests of the parent, but will also have its own properties and tests. You must include `extends_sequence ParentSequence` in the child for this to work. See argonaut_conformance_sequence.rb as an example.


### Adding Tests to a Sequence

Tests can be added to a sequence through the function "test".  Each test contains some metadata about itself followed by a series of "assertions". An assertion simply checks to see if some value evaluates to true. If one assertion evaluates to false, then the test ends and the rest of the assertions are not run. 
 
```ruby
test 'Short description of what this assertion tests for' do 
   metadata {
      id '01'
      link 'You can specify a link here display when the user opens the test result. This is optional'
      desc 'A longer description of what this assertion tests for'
   }
   your code here
   assert (expression that evaluates to a boolean), 'This message displays on failure'
end
```

# Creating A Module File
Once you have the sequences you want to add, you can add them to an existing module file or create a new one. 


