* The /misc directory is combersome.  Split out the message xml files into a /messages directory.

* Incorporate a new naming schema for the message xml files {transaction identifier}_{major ver}{minor ver}.  The minor verison would be optional.  Example: a health care 837p message xml file would be name 837p_4010 or 837p_4010X098.  The current messages would remain, to provide backwards compatibility.

* Add Composite methods for accessing and setting.

* Add Rails-like standard functions with the appropriate behavior (blank?, size, count, length...)  Will keep the current methods such as has_content? for backwards compatibility

* Revamp the error trapping & reporting to raise more comprehensive error messages.

* Keep the recursion for the loops, however restructure the code to be more readable and less recursion elsewhere.

* In Parsing, add checks to ensure proper loops / sub-loops are created.


