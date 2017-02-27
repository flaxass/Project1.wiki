Класс для управления сервисом.

Содержит 2 поля:
```java
    private XlsToDocService xlsToDocService;
private XlsxToDocxService xlsxToDocxService;
```
1 Конструктор:
```
private ServiceManager(){
    super();
    xlsToDocService = (XlsToDocService) ServiceFactory.createService(new XlsToDocServiceImpl());
    xlsxToDocxService = (XlsxToDocxService) ServiceFactory.createService(new XlsxToDocxServiceImpl());
}
```
3 метода:
```
    /**
 * @return
 */
public XlsToDocService getXlsToDocService(){
    return xlsToDocService;
}
/**
 * @return
 */
public XlsxToDocxService getXlsxToDocxService(){
    return xlsxToDocxService;
}

    public static ServiceManager getInstance(){
    return new ServiceManager();
}
```