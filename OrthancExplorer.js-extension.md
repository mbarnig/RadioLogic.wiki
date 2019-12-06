The [Javascript code](https://github.com/mbarnig/RadioLogic/blob/master/RadioLogicCreator/Resources/OrthancExplorer.js) to add to the Orthanc Explorer Javascript is located in the folder */RadioLogicCreator/Resources/*. The script adds new elements into the Jquery Framework.

`$('#patient').live('pagebeforecreate', function() {`    
`  var b = $('<a>')`   
`    .attr('data-role', 'button')`    
`    .attr('href', '#')`   
`    .attr('data-icon', 'action')`    
`    .attr('data-theme', 'e')`   
`    .text('Create clinical case from this patient');`   
`  b.insertBefore($('#patient-delete').parent().parent());`   
`  b.click(function() {`   
`    if ($.mobile.pageData) {`   
`		var myURL = myFunction("Patient");`   
`		window.open(myURL, '_self');`  
`    }`   
`  });`   
`});`  




