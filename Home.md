Welcome to the go-drink wiki!

Overview:

![image](https://github.com/user-attachments/assets/914fa035-645b-4867-b204-e1d4c7375948)

<details>
<summary>D2-Diagram Source Code</summary>

```d2
**.*Browser* -> WebApp-Standard-Komponenten
WebApp-Standard-Komponenten -> sx-cluster.Web-Frontend-Server 
WebApp-Standard-Komponenten -> sx-cluster.GoDrink-Backend

sx-cluster.shape: cloud

port39 {
    kühlschrank-raspi {
        NFC-Reader-Service <- WebApp-Hardware-Funktionen
        Barcode-Service <- WebApp-Hardware-Funktionen
        WebApp-Hardware-Funktionen <- Browser: localhost
    }
    
    laptop: {
        Browser
    }
}

WebApp-Standard-Komponenten

extern {
    Browser
}
```

</details>