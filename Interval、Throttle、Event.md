#### event

    //点击事件
    view.clicks { ... }
    //文本改变
    editText.textChanges { ... }

#### interval

    T.interval(10f) { //整数为秒 10f为10s 0.5f为0.5s也就是500ms
        //开始时
        start { ... }
        //完成时
        completed { ... }
        //计时时间回调（倒数）
        next { ... }
    }



#### throttle

    //节流器
    //使用在view事件中
    view.throttle(5f).clicks { //也支持这样写 view throttle 5f clicks {...}
        //TODO
    }
    
    //使用在内部里
    view.clicks {
        throttle(5f) {
            //TODO
        }
    }
    
    eg : 
    //支持infix
    button throttle 5f clicks {
        interval(5f) {
            start {
                isEnabled = false
            }
            completed {
                isEnabled = true
            }
            next {
                text = this.toString()
            }
        }
    }
    //or 
    button.clicks {
        throttle(5f) {
            interval(5f) {
                ...
            }
        }
    }


