# What is XML? Usage of XML in Structured Writing

XML (Extensible Markup Language) is a markdown language similar to HTML. But unlike HTML, which does not have any predefined tags, in XML the author has to define the tags according to their needs. 

_For example,_
|HTML Tag: `<h1>`This is heading`</h1>`
|----|
|XML Tag: `<heading>` This is heading `</heading>`|

XML helps store data that can later be shared, searched, and stored.

Below is the syntax of XML, which contains only one root element, which is the parent of all other elements.

`<root>`  
&nbsp; &nbsp;`<child>`  
&nbsp; &nbsp; &nbsp;`<subchild>`........`</subchild>`  
&nbsp;&nbsp;`</child>`  
`</root>` 

XML never displays information; it only helps in data storage.

In the following example, XML document stores the information of students data where students database is the root element.

`<students_database>`  
&nbsp; &nbsp; `<student>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<name>` Jim `</name>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<gender>`Male `</gender>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<subject>` Arts `</subject>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<college>` University of Mumbai `</college>`  
&nbsp; &nbsp; `</student>`  
`</students_database>`  

XML allows data to be transferred with detailed data descriptions, which can be used to verify data accuracy, store data consistently across platforms, and automatically customize data presentation for different users.

XML helps to structure the data we see on webpages.

The XML files are all text files that contain e-commerce transactions, numerous APIs, mathematical equations, customer details, and inventory status.

### XML Documents Contains Elements and Attributes

**XML elements** includes text, attributes, other elements or mix of all of these.

`<students_database>`  
&nbsp; &nbsp; `<student>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<name>` Jim `</name>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<gender>`Male `</gender>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<subject>` Arts `</subject>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<college>` University of Mumbai `</college>`  
&nbsp; &nbsp; `</student>`      
&nbsp; &nbsp; `<student>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<name>` Zen`</name>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<gender>`Male `</gender>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<subject>` Commerce`</subject>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<college>` University of Columbia`</college>`  
&nbsp; &nbsp; `</student>`  
`</students_database>`   

In the above XML document `<name>` `<gender>` `<subject>` and `<college>` have text content as it contains text.  
And `<students_database>` and `<student>` have element contents, as they contains elements.

**XML attributes** contains data related to specific element.  
In the following example `<student>` element contains **geo** attribute. 

`<students_database>`  
&nbsp; &nbsp; `<student geo="domestic">`  
&nbsp; &nbsp; &nbsp; &nbsp; `<name>` Jim `</name>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<gender>`Male `</gender>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<subject>` Arts `</subject>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<college>` University of Mumbai `</college>`  
&nbsp; &nbsp; `</student>`    
&nbsp; &nbsp; `<student geo="international">`  
&nbsp; &nbsp; &nbsp; &nbsp; `<name>` Zen`</name>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<gender>`Male `</gender>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<subject>` Commerce`</subject>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<college>` University of Columbia`</college>`  
&nbsp; &nbsp; `</student>`  
`</students_database>`
  

## Usage of XML in Structured Writing

Structure writing includes content that applies to structural and semantic rules, allowing machine processing to meet specific business requirements.

Using structure writing with XML allows organisations to implement content organisation requirements.

For example: Lets consider the students database, a simple structured document. A typical students database requires several components: name, gender, subject, college and geological location.

Structured writing includes the elements. Elements are content units. They can contain text or other elements and can be organized in hierarchical trees.

`<students_database>`  
&nbsp; &nbsp; `<student geo="domestic">`  
&nbsp; &nbsp; &nbsp; &nbsp; `<name>` Jim `</name>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<gender>`Male `</gender>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<subject>` Arts `</subject>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<college>` University of Mumbai `</college>`  
&nbsp; &nbsp; `</student>`    
&nbsp; &nbsp; `<student geo="international">`  
&nbsp; &nbsp; &nbsp; &nbsp; `<name>` Zen`</name>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<gender>`Male `</gender>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<subject>` Commerce`</subject>`  
&nbsp; &nbsp; &nbsp; &nbsp; `<college>` University of Columbia`</college>`  
&nbsp; &nbsp; `</student>`  
`</students_database>`  

The structure specifies that the **student** element is a child of **students database** element.   
The **student** element contains student data elements.  

**Student** element has a attribute with name-value pair that is, geo="domestic” or geo="international”

### Conclusion

The structure of an XML document can only be valid if it matches the structure specified in the structure definition.
Structure writing is the concept, and XML is the specification that allows structure writing to be used with plain text files.





  

 






