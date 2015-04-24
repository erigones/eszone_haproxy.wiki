#Generating configuration file

After you are finished playing with blocks (configuration ones), it is time to move to a next step. Logical is to bring most currently posted configuration blocks into a template or a temporary file if you want and to have something to run validation and deployment processes against.

When template file is generated, only newest configuration blocks with a unique combination of section and section name are used. For example, if you posted a backend section called webservers yesterday and today posted its updated version, only today's version will be used in a final configuration file.