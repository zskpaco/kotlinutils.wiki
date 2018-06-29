

    //save 保存
    sharedPreferences {
        putBoolean(k,v)
        putString(k,v)
        putInt(k,v)
        putLong(k,v)
        putSerializable(k,v)
    }.commit()
    
    //get 获取
    sharedPreferences {
        getBoolean(k)
        getString(k)
        getInt(k)
        getLong(k)
        getSerializable(k)
    }
    
    //infix 
    //支持 String,Int,Long,Boolean,Serializable
    value prefs key
    //例如
    "zhangsan" prefs "username"
    ...
    
    //开启，在Application中使用
    enableSharedPreferences("prefs name")


