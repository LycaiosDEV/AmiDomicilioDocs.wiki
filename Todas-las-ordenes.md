Listamos todas las ordenes del cliente.

`
    WebData data = new WebData();
    data.Data.Add(Globals.User.Token);
    data.Data.Add(page);
    await Globals.Socket.SendMessage(WebType.GetAllOrders, data, CallBack);
`