1. if:detail() functions manages the details binding.

2. The code only displays the details if you click the details link. this is because the code will only display the details if details in non-null.

3. the application loads the details when you click on the details link. the application achieves this with the <small><a href="#" data-bind="click: $parent.getBookDetail">Details</a></small> action trigger.
