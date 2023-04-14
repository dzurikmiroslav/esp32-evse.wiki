```berry
import evse
import aux


class MyDriver
  def every_1s()
    
    evse.log(aux.read('IN1'))
  end
end

var d = MyDriver()

evse.add_driver(d)
```