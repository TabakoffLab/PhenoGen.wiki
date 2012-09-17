In the instant client directory there should be a file called tnsnames.ora as follows:

<pre>
dev.ucdenver.pvt=
	(DESCRIPTION =
		(ADDRESS_LIST =
			(ADDRESS = (PROTOCOL = TCP)(HOST = phenogen.ucdenver.edu)(PORT = 1521))
		)
		(CONNECT_DATA =
			(SERVICE_NAME = dev.ucdenver.pvt)
			)
		)
test.ucdenver.pvt=
	(DESCRIPTION =
		(ADDRESS_LIST =
			(ADDRESS = (PROTOCOL = TCP)(HOST = phenogen.ucdenver.edu)(PORT = 1521))
		)
		(CONNECT_DATA =
			(SERVICE_NAME = test.ucdenver.pvt)
			)
		)
prod.ucdenver.pvt=
	(DESCRIPTION =
		(ADDRESS_LIST =
			(ADDRESS = (PROTOCOL = TCP)(HOST = phenogen.ucdenver.edu)(PORT = 1521))
		)
		(CONNECT_DATA =
			(SERVICE_NAME = prod.ucdenver.pvt)
			)
		)


</pre>


[[Oracle Administration|Go back to Oracle Administration]]