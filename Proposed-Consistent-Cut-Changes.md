The Consistent Cut feature of Streams 3.2.2 helps support at-least-once tuple processing.  Follow [this link](https://www-01.ibm.com/support/knowledgecenter/SSCRJU_3.2.2/com.ibm.streams.dev.doc/doc/consistentregions.html)  to the knowledge page center for details.

Operators in a consistent region need to handle
* drain (used to submit any pending tuples in preparation for checkpoint) 
* checkpoint (used to save operator state, if any) 
* reset (to recover to a consistent state) & resetToInitialState

Source operators need to make use of permits to ensure they are recoverable.

This page gives a high-level description of how the operators in this toolkit will be modified for Consistent Cut.  

###InetSource

InetSource will be disallowed in a consistent region.   It pulls state from an external source, and there is no way to replay that state.  


### HTTPGetStream
HTTPGetStream will be disallowed in a consistent region. 

### HTTPGetXMLContent

### HTTPPost
HTTPPost cannot be placed at the start of a consistent region. It has no internal state and therefore does not implement the state handling API

### HTTPTupleInjection

### HTTPTupleView

### HTTPXMLInjection

### HTTPXMLView

### WebContext

### WebSocketInject

### WebSocketSend