# Page 2

```mermaid
 graph LR;
***


subgraph A-LAB PC NLQCUDA8238386
  LabApp
  subgraph "Standaard netwerkkaart van PC"
    MyKftNet([MyKftNet])
  end 
  subgraph "Extra netwerkkaart"
    Ethernet3(["Ethernet3 169.254.88.6 ❌ geen netwerkkabel"])
    Ethernet4(["Ethernet4 (Uitgeschakeld)"])
  end
end

LabApp <----> Ethernet3
LabApp <---->MyKftNet
Ethernet4 <----> Switch([Switch])
Switch <----> Eco1([Metrohm Eco Device<br>169.254.88.7])
Switch <----> Eco2([Metrohm Eco Device<br>169.254.88.8])
Switch <----> Eco3([Metrohm Eco Device<br>169.254.88.9])
MyKftNet <----> HeinzNetwork(["Heinz Netwerk"])
```

