# Server

holds a set of corpus files and a list of annotation modules and basically just exists to pass information between other components.

# [[Annotation Modules]]

receive values for a particular set of tiers from the server and returns suggestions for some other set of tiers; optionally also receives manually corrected values for those tiers so that whatever model or rules can be updated.

# Interface

receives data and displays it to the user and sends their edits back to the server.