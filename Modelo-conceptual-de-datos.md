*user_roles* 
--------------
 user_id    | BINARY(16)    

 roles      | ENUM  

*appuser* 
--------------
 dtype         | VARCHAR(31)    

 id            | BINARY(16)     

 version       | INT(11)        

 email         | VARCHAR(255)   

 hashed_password | VARCHAR(255) 

 username      | VARCHAR(255)

 numero_telefono | VARCHAR(255) 

 tipousuario   | VARCHAR(255)   

*consulta* 
--------------
 id           | BINARY(16)     

 descripcion  | VARCHAR(255)   

 emailcontacto | VARCHAR(255)

 resuelta      | BIT(1)         

*contrato* 
--------------
 id            | BINARY(16)     

 costemensual  | DECIMAL(10,2)  

 fecha_fin     | DATE           

 fecha_inicio  | DATE           

 cliente_id    | INT            

 servicio_id   | INT            

*llamada* 
--------------
 id          | BINARY(16)     

 duracion    | INT(11)        

 fecha       | DATETIME(6)    

 numero      | VARCHAR(255)   

 telefonia_id | BINARY(16)     

*servicio* 
--------------
 tipo_servicio          | VARCHAR(31)   

 id                    | BINARY(16)     

 name                  | VARCHAR(255)  

 precio                | FLOAT         

 tiposervicio          | VARCHAR(255)  

 velocidad_contratada_mb| FLOAT         

 llamadas_maximas      | INT(11)       

 minutos_consumidos    | INT(11)       

 minutos_maximos       | INT(11)       

 llamadas_realizadas   | INT(11)       

 numeros_bloqueados     | VARBINARY(255)

 tipomovil             | VARCHAR(255)  

 datos_consumidosgb    | DOUBLE        

 datos_diarios         | VARBINARY(255)

 datos_maximosgb       | DOUBLE        

 roaming               | BIT(1)        
