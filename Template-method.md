* Define un esqueleto con una clase base.

* Define el orden de ejecucion de los metodos.

* Sus hijos implementan las funciones de la clase base.

```
using System;
using System.Collections.Generic;
 
namespace Coding.Exercise
{
    public abstract class Order
    {
        public abstract string SelectProduct();
 
        public abstract string Pay();
 
        public abstract string Delivery();
 
        public List<string> ProcessOrder()
        {
            var list = new List<string>();
            list.Add(SelectProduct());
            list.Add(Pay());
            list.Add(Delivery());
            return list;
 
        }
 
    }
 
    public class OnlineProduct : Order
    {
        public override string Delivery()
        {
            return "producto despachado a cliente";
        }
 
        public override string Pay()
        {
            return "producto pagado por paypal";
        }
 
        public override string SelectProduct()
        {
            return "producto seleccionado en tienda virtual";
        }
    }
 
    public class StoreProduct : Order
    {
        public override string Delivery()
        {
            return "producto despachado a cliente";
        }
 
        public override string Pay()
        {
            return "producto pagado por pos";
        }
 
        public override string SelectProduct()
        {
            return "producto seleccionado en tienda";
        }
    }
}
```