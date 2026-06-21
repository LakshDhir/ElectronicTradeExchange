Optivex Design Team 3

Components: 

Server: This is the only component linked with the client interface. It receives requests from the client such as insert order, cancel order, set limit, and subscription requests. Its main purpose is to decode the information using the protocols and convey it to the other components. It also sends and broadcasts response and order book changes to the clients. 

Risk Engine: This part of the exchange is tasked with ensuring that orders placed by the client do not exceed pre-defined or user defined limits. In the adversarial case, the order or its cancellation will not pass through to the order book.

Orderbook or Matching Engine: This is the primary part of the exchange which defines an orderbook per instrument which stores and facilitates trades between clients. The matching engine does a price-time priority check and attempts to match the best bid with the best ask.


Communication Between Components:

In all our datapaths, we have used TCP over UDP as it is more reliable and secure as compared to the latter. This is because it ensures proper packet transfer and assimilation and avoids loss of information. A tradeoff here is that UDP, although faster, does not reliably transfer data. We have also not used any multi threading as it may compromise synchronisation and correctness. We would like the risk engine to be updated with the current orderbook status before processing the next request which would be tough to achieve with multi threading. The three components are processes over a single thread each. 

Client and Server:

There are five types of requests that a client can make to the server:

Login Request: The client provides their username and password which is authenticated by the server and sends back a response. The client thereafter can access all the available services.

Insert Order: The client provides all the order details including price, side, quantity, and instrument symbol. This is decoded by the server (more particularly, the instrument symbol is decoded to its order book id) and forwarded to the risk engine. Once the order is successfully inserted into the order book, the server sends back a positive response to the client.

Cancel Order: The client may request cancellation of a previously placed order. Since the clients are not aware of the internally stored order id but they have a separate local id stored in their systems, the server maps the local id to its corresponding global id and sends that to the risk engine. Once the order is successfully cancelled from the order book, the server sends a positive response to the client.

Subscription requests: The client requests a particular info subscription in which they receive all the relevant updates in the order book. Once the request is successful, the server stores the client’s user id under that subscription and when the book is updated, broadcasts the update to the clients.

Setting Risk Limits: The client has the ability to set their own risk limits if they have purchased that service. The updated limits are sent to the risk engine.

An admin may also make a special request to the server to add instruments, once they have logged in successfully. This is directly sent from the server to the orderbook and on successful addition of the instrument, a positive response is sent back to the client.

Server and Risk Engine:

Once the server has decoded the insert/cancel order information sent by the client, this is forwarded to the risk engine which checks against the pre-defined or user defined limits and reports back to the server if the limit is exceeded. In such a case, the order is
not forwarded to the order book. The server also needs to share the new limits defined by the client with the risk engine. Upon successfully carrying out these requests, the risk engine sends a positive response to the server which is propagated to the client.


Risk Engine and Orderbook

After the request of the user is validated by the risk engine then the request is forwarded to the order book corresponding to the order book id as decoded earlier by the server. Then depending upon the type of request the order book updates accordingly. The update in the orderbook is reflected back to the risk engine so that the risk engine calculates the limits before the next request starts processing. Basically the trade updates(if they happen) contain the Bid user, Ask user, quantity, price, timestamp and aggressor side. If an order is cancelled then the details of the user, timestamp, side and remaining quantity are communicated to the risk engine. 

Server and Orderbook

The changes in the orderbook need to be broadcasted to the public so that they can view the current state of the market and any new trades happening at any instant. For any trade happens all the subscribed clients to that service are communicated with the price, quantity and the aggressor side. While the client who traded would privately receive the details of the order id, side and whether or not they were the aggressor. An insert/cancel order would be visible to all the subscribed clients and an acknowledgement would reach the user.


Exchange Initialisation: When the exchange is started it would start building sockets for connection between the client and server. Clients would send requests to the server which contains a socket for listening to the requests.  


Data Structures used : 

For storing bids/asks of the orderbook we will be using a map of deque where the key is the price of the bid/ask and the value is the deque of timestamps of the resting orders. This gives us an O(logn) insertion time to insert an order into the orderbook and O(1) cancellation time to cancel any particular order. 

For the risk engine we will be using an unordered map from user to quantity to check the  max_outstanding_quantity limit at user level and an unordered map from the pair - {user,instrument} to the pair - {quantity,amount} to check the max_outstanding_quantity/ max_outstanding_amount limit at instrument level.

An unordered map from the user to the timestamps deque to check the message_rate_rolling_limit and 2 unordered maps from the pair {user,instrument} to quantity deque and amount deque for the order_quantity_rolling_limit and the order_amount_rolling_limit respectively.


An unordered map from the user to the tuple - {quantity, amount, timestamp} and an unordered map from the pair - {user,instrument} to the tuple - {quantity, amount, timestamp} for storing the risk limits of max quantity, amount & message rate provided by the users for instruments. 

For the server we will be using an unordered map from the instruments symbol to the order book Id and two vectors storing the list of users for the Top_of_book & Price_depth_book services respectively.

An unordered map of user to local order id to identify what order is being concerned and an unordered map from global to local order id in the server that would be needed during broadcast. 

Algorithms Used : 

Whenever a cancellation/trade happens, binary search on timestamps in the risk engine must be performed to remove the particular order (to update quantity and amount in window) from the deque. 

Edge Case:

If a particular order is rejected by the risk engine, then it is not partially executed and is directly sent back as an error to the client via the server.

Component Ownership:

Risk Engine + Info : Prabuddha Sinha
Order Book : Laksh Dhir



