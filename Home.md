Welcome to the Using_HTTP_AsyncTask_JSON wiki!

1) Async task is created as inner class of MainActivity. Inner class ensures all variables can be accessed by methods within main class object. Since the async class is an inner class all variables from main activity task as visible.
2) If async task is kept as an outer class then we need to ensure we can pass data through messaging.
3) Issue with Async task usage is due to device rotation where we can have memory leaks associated with multiple async task getting created on stopping and restarting of Main Activity (which in turn will create new instances of Async Task). The prior async tasks which would have done the HTTP request would not be able to update to the UI since a new instance is created. As such data gathered is not used. Way around this is to use loaders.


Lessons learnt:
1) Ensure grade module uses SDK version and compile tools associated with host build environment.
2) HAXM installation has to launched in path Android\sdk\extras\intel\Hardware_Accelerated_Execution_Manager if an earlier acceleration was used.
