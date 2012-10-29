Here's a query to show the number of connections and sources.  Maybe useful for troubleshooting and viewing increasing connection counts in the DB.
<pre>
SELECT MACHINE, PROGRAM, COUNT(*) FROM V$SESSION
HAVING COUNT(*) > 1
GROUP BY MACHINE, PROGRAM ORDER BY 1,2;
</pre>