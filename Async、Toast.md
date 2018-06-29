#### async

    //异步
    doAsync { ... }
    doAsync { //使用主线程
        uiThread { ... }
    }
    
    T.doAsync { ... }


#### toast
    在Context下使用
    //Toast.LENGHT_SHORT
    toast("")
    //Toast.LENGTH_LONG
    toastLong("")

