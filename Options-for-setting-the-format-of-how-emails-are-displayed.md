Many of the different display methods allow you to decide how email addresses should be displayed

The description of the display method should indicate if this is the case. If so then use the syntax below to set the format your require.

`$display->emailDisplayFormat=1;`  display the email in the normal Joomla fashion. To the user it will appear as a normal mailto link to contact. Joomla will Obfuscate it to prevent harvesting by bots and spammers, without visible changes to the address for human visitors.

`$display->emailDisplayFormat=2;` a link of the form Email Contact via ramblers.org.uk will be displayed 

`$display->emailDisplayFormat=3;` do not display, no email address will be displayed

`$display->emailDisplayFormat=4;` display as name (at) domain so joe@somewhere.com would become joe (at) somewhere.com