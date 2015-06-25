Source files are located in src/plugin/parse-htmlraw/src.  
Parser.java and Uploader.java are located in the ee.ut.cs package, json related files are in org.json package and the HtmlRawParser.java is located in the org.apache.nutch.parse.htmlraw package.
  
  
    HtmlRawParser.filter () -> ParseResult 
Called for by nutchWax, it generates a random file, loads the given html in it and gives the files location to the Parser object. There it receives the returned json and gives that to the Uploader object for uploading. Lastly, it deletes the created file.

**Parser.accessLint (String fileaddress) -> JSONObject**  
Takes an address of a file and reads the contents from it.  
This is required because access_lint requires a file to read from.
Matches generated json with WCAG criteria from a predetermined array.  
**@return** - JSONObject with criteria and result (PASS,NA,FAIL)  

**Uploader.PostGrades (JSONObject json, String domain, String url) -> Boolean**  
Takes a JSONObject with the data to post, String with domain name and url which is just the bit behind the domain (e.g "github.com" is the domain and "jaansusi/WCAGgrader/wiki/" is the url, no need to save domain data twice. This is to make it easier to search afterwards.  
**@return** - Boolean with True of False depending on if the uploading succeeded

