//[tkview](../../index.md)/[se.skoview.view](index.md)



# Package se.skoview.view  
 [js] 

Och här dokumenterar vi hippo

   


## Types  
  
|  Name |  Summary | 
|---|---|
| <a name="se.skoview.view/ContractListRecord///PointingToDeclaration/"></a>[ContractListRecord](-contract-list-record/index.md)| <a name="se.skoview.view/ContractListRecord///PointingToDeclaration/"></a>[js]  <br>Content  <br>data class [ContractListRecord](-contract-list-record/index.md)(**contractName**: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), **description**: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), **domain**: [ServiceDomain](../se.skoview.model/-service-domain/index.md), **domainName**: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html))  <br><br><br>|
| <a name="se.skoview.view/ResetCacheButton///PointingToDeclaration/"></a>[ResetCacheButton](-reset-cache-button/index.md)| <a name="se.skoview.view/ResetCacheButton///PointingToDeclaration/"></a>[js]  <br>Content  <br>class [ResetCacheButton](-reset-cache-button/index.md)(**label**: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)) : SimplePanel  <br><br><br>|
| <a name="se.skoview.view/Texts///PointingToDeclaration/"></a>[Texts](-texts/index.md)| <a name="se.skoview.view/Texts///PointingToDeclaration/"></a>[js]  <br>Content  <br>object [Texts](-texts/index.md)  <br><br><br>|


## Functions  
  
|  Name |  Summary | 
|---|---|
| <a name="se.skoview.view//contractListView/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[contractListView](contract-list-view.md)| <a name="se.skoview.view//contractListView/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[js]  <br>Content  <br>fun Container.[contractListView](contract-list-view.md)(state: [RivState](../se.skoview.model/-riv-state/index.md))  <br><br><br>|
| <a name="se.skoview.view//domainView/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[domainView](domain-view.md)| <a name="se.skoview.view//domainView/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[js]  <br>Content  <br>fun Container.[domainView](domain-view.md)(state: [RivState](../se.skoview.model/-riv-state/index.md))  <br><br><br>|
| <a name="se.skoview.view//footerInfo/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[footerInfo](footer-info.md)| <a name="se.skoview.view//footerInfo/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[js]  <br>Content  <br>fun Container.[footerInfo](footer-info.md)(state: [RivState](../se.skoview.model/-riv-state/index.md))  <br><br><br>|
| <a name="se.skoview.view//getClickableDomainComponent/#kotlin.String#kotlin.String?#io.kvision.core.Color/PointingToDeclaration/"></a>[getClickableDomainComponent](get-clickable-domain-component.md)| <a name="se.skoview.view//getClickableDomainComponent/#kotlin.String#kotlin.String?#io.kvision.core.Color/PointingToDeclaration/"></a>[js]  <br>Content  <br>fun [getClickableDomainComponent](get-clickable-domain-component.md)(domainName: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html), display: [String](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)? = null, col: Color = Color.hex(0x008583)): Div  <br><br><br>|
| <a name="se.skoview.view//getDefaultDomainVersion/#se.skoview.model.RivState#se.skoview.model.ServiceDomain/PointingToDeclaration/"></a>[getDefaultDomainVersion](get-default-domain-version.md)| <a name="se.skoview.view//getDefaultDomainVersion/#se.skoview.model.RivState#se.skoview.model.ServiceDomain/PointingToDeclaration/"></a>[js]  <br>Content  <br>fun [getDefaultDomainVersion](get-default-domain-version.md)(state: [RivState](../se.skoview.model/-riv-state/index.md), domain: [ServiceDomain](../se.skoview.model/-service-domain/index.md)): [Version](../se.skoview.model/-version/index.md)?  <br><br><br>|
| <a name="se.skoview.view//headerNav/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[headerNav](header-nav.md)| <a name="se.skoview.view//headerNav/io.kvision.core.Container#se.skoview.model.RivState/PointingToDeclaration/"></a>[js]  <br>Content  <br>fun Container.[headerNav](header-nav.md)(state: [RivState](../se.skoview.model/-riv-state/index.md))  <br><br><br>|
| <a name="se.skoview.view//mkFilteredDomainVersionsList/#se.skoview.model.RivState#se.skoview.model.ServiceDomain/PointingToDeclaration/"></a>[mkFilteredDomainVersionsList](mk-filtered-domain-versions-list.md)| <a name="se.skoview.view//mkFilteredDomainVersionsList/#se.skoview.model.RivState#se.skoview.model.ServiceDomain/PointingToDeclaration/"></a>[js]  <br>Content  <br>fun [mkFilteredDomainVersionsList](mk-filtered-domain-versions-list.md)(state: [RivState](../se.skoview.model/-riv-state/index.md), domain: [ServiceDomain](../se.skoview.model/-service-domain/index.md)): [List](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)<[Version](../se.skoview.model/-version/index.md)>  <br><br><br>|


## Properties  
  
|  Name |  Summary | 
|---|---|
| <a name="se.skoview.view//contractTextDiv/#/PointingToDeclaration/"></a>[contractTextDiv](contract-text-div.md)| <a name="se.skoview.view//contractTextDiv/#/PointingToDeclaration/"></a> [js] var [contractTextDiv](contract-text-div.md): Div   <br>|
| <a name="se.skoview.view//rivTaPageTop/#/PointingToDeclaration/"></a>[rivTaPageTop](riv-ta-page-top.md)| <a name="se.skoview.view//rivTaPageTop/#/PointingToDeclaration/"></a> [js] var [rivTaPageTop](riv-ta-page-top.md): Div   <br>|

