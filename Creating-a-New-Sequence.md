Testing in Inferno is split up into discrete "sequences". Each sequence represents some aspect of the API you want to test and is comprised of smaller "assertions". For example, the Conformance Statement sequence is meant to test if the specified server is able to supply a properly formatted conformance statement. It does this by checking a series of assertions and determines the sequence result based on if each assertion passed or failed. 

## Creating a Sequence File
These sequences are defined by files under the lib/app/modules directory. Each sequence derives from the SequenceBase class which provides properties and functionality needed to run the sequence. 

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

### Adding Assertions

Assertions can be added to a sequence through the function "test". 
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




