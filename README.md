General

```mermaid
sequenceDiagram
    participant Scheduler as Scheduler
    participant P as cybolt-sfdc-s4hana-sync-papi
    participant SSFDC as cybolt-salesforce-sapi
    participant SSAP as cybolt-sap-s4hana-sapi
    
    Note over Scheduler,P: 1. El Scheduler de PAPI se activa
    
    P->>SSFDC: 1.1 GET /opportunities?status=Ready to Sync
    activate SSFDC
    SSFDC-->>P: 1.2 Respuesta 200 (Lote de Oportunidades Enriquecidas)
    deactivate SSFDC
    
    loop Para cada Oportunidad en el Lote
        Note over P: 2. Transformación de Datos (SFDC -> SAP)
        
        Note over P,SSAP: 3. Bloque de Confiabilidad (Until Successful)
        P->>SSAP: 3.1 POST /salesorders (Creación)
        activate SSAP
        
        alt Creación Exitosa (201)
            SSAP-->>P: 3.2 Respuesta 201 (Orden Venta Creada)
            
            P->>SSFDC: 3.3 PATCH /opportunities/{id} (Status: Synced)
            activate SSFDC
            SSFDC-->>P: 3.4 Respuesta 200/204
            deactivate SSFDC
        else Fallo Crítico (Error Handler)
            SSAP--xP: 3.2 Error (Fallo persistente tras reintentos)
            
            P->>SSFDC: 3.3 PATCH /opportunities/{id} (Status: Failed)
            activate SSFDC
            SSFDC-->>P: 3.4 Respuesta 200/204
            deactivate SSFDC
        end
        
        deactivate SSAP 
    end
```
Salesforce

```mermaid
sequenceDiagram
    participant P as cybolt-sfdc-s4hana-sync-papi
    participant SSFDC as cybolt-salesforce-sapi
    participant SFDC as Salesforce Core
    
    Note over P,SSFDC: SAPI como Proxy/Fachada para Salesforce
    
    P->>SSFDC: 1. GET /opportunities?status=Ready to Sync
    activate SSFDC
    
    SSFDC->>SFDC: 1.1 Ejecutar SOQL (Filtrar por Status y obtener datos enriquecidos)
    activate SFDC
    SFDC-->>SSFDC: 1.2 Datos de Oportunidades y Líneas
    deactivate SFDC
    
    SSFDC-->>P: 1.3 Respuesta 200 (Lote en Modelo Canónico)
    deactivate SSFDC
    
    P->>SSFDC: 2. PATCH /opportunities/{id} (Actualizar Status)
    activate SSFDC
    SSFDC->>SFDC: 2.1 Actualizar campo Integration_Status__c
    activate SFDC
    SFDC-->>SSFDC: 2.2 Confirmación
    deactivate SFDC
    SSFDC-->>P: 2.3 Respuesta 200/204
    deactivate SSFDC
    
    P->>SSFDC: 3. POST /invoices (Creación de Factura)
    activate SSFDC
    SSFDC->>SFDC: 3.1 Crear registro de Factura
    activate SFDC
    SFDC-->>SSFDC: 3.2 ID de Factura Creada
    deactivate SFDC
    SSFDC-->>P: 3.3 Respuesta 201
    deactivate SSFDC
```
SAP

``` mermaid
sequenceDiagram
    participant P as cybolt-sfdc-s4hana-sync-papi
    participant SSAP as cybolt-sap-s4hana-sapi
    participant SAP as SAP S/4HANA (OData)
    
    Note over P,SSAP: SAPI como Proxy/Fachada para SAP
    
    P->>SSAP: 1. GET /invoices?status=Ready to Sync
    activate SSAP
    
    SSAP->>SAP: 1.1 Llamada OData (Filtrar por Status y obtener Factura enriquecida)
    activate SAP
    SAP-->>SSAP: 1.2 Datos de Facturas
    deactivate SAP
    
    SSAP-->>P: 1.3 Respuesta 200 (Lote en Modelo Canónico)
    deactivate SSAP
    
    P->>SSAP: 2. PATCH /invoices/{id} (Actualizar Status)
    activate SSAP
    SSAP->>SAP: 2.1 Llamada OData (Actualizar campo Integration_Status)
    activate SAP
    SAP-->>SSAP: 2.2 Confirmación
    deactivate SAP
    SSAP-->>P: 2.3 Respuesta 200/204
    deactivate SSAP
    
    P->>SSAP: 3. POST /salesorders (Creación de Orden Venta)
    activate SSAP
    SSAP->>SAP: 3.1 Llamada OData (Crear Orden de Venta)
    activate SAP
    SAP-->>SSAP: 3.2 ID de Orden Creada
    deactivate SAP
    SSAP-->>P: 3.3 Respuesta 201
    deactivate SSAP

```