Firsttime Result avec le user bphamel creer

[Nest] 11904  - 2025-05-06, 9:35:07 a.m.   ERROR [TypeOrmModule] Unable to connect to the database. Retrying (9)...
Error: ER_NOT_SUPPORTED_AUTH_MODE: Client does not support authentication protocol requested by server; consider upgrading MySQL client
    at Handshake.Sequence._packetToError (C:\poc\api\node_modules\mysql\lib\protocol\sequences\Sequence.js:47:14)
    at Handshake.ErrorPacket (C:\poc\api\node_modules\mysql\lib\protocol\sequences\Handshake.js:123:18)
    at Protocol._parsePacket (C:\poc\api\node_modules\mysql\lib\protocol\Protocol.js:291:23)
    at Parser._parsePacket (C:\poc\api\node_modules\mysql\lib\protocol\Parser.js:433:10)
    at Parser.write (C:\poc\api\node_modules\mysql\lib\protocol\Parser.js:43:10)
    at Protocol.write (C:\poc\api\node_modules\mysql\lib\protocol\Protocol.js:38:16)
    at Socket.<anonymous> (C:\poc\api\node_modules\mysql\lib\Connection.js:88:28)
    at Socket.<anonymous> (C:\poc\api\node_modules\mysql\lib\Connection.js:526:10)
    at Socket.emit (node:events:519:28)
    at addChunk (node:internal/streams/readable:561:12)
    --------------------
    at Protocol._enqueue (C:\poc\api\node_modules\mysql\lib\protocol\Protocol.js:144:48)
    at Protocol.handshake (C:\poc\api\node_modules\mysql\lib\protocol\Protocol.js:51:23)
    at PoolConnection.connect (C:\poc\api\node_modules\mysql\lib\Connection.js:116:18)
    at Pool.getConnection (C:\poc\api\node_modules\mysql\lib\Pool.js:48:16)
    at C:\poc\api\src\driver\mysql\MysqlDriver.ts:1268:18
    at new Promise (<anonymous>)
    at MysqlDriver.createPool (C:\poc\api\src\driver\mysql\MysqlDriver.ts:1265:16)
    at MysqlDriver.connect (C:\poc\api\src\driver\mysql\MysqlDriver.ts:400:36)
    at DataSource.initialize (C:\poc\api\src\data-source\DataSource.ts:249:27)
    at dataSourceFactory (C:\poc\api\src\app.module.ts:81:58)

I replace package mysql by mysql2

for mysql 8.0  create user service 



CREATE USER 'your_username'@'localhost' IDENTIFIED BY 'your_password';
GRANT ALL PRIVILEGES ON *.* TO 'your_username'@'localhost' WITH GRANT OPTION;
FLUSH PRIVILEGES;

GRANT ALL PRIVILEGES ON *.* TO 'your_username'@'localhost' WITH GRANT OPTION;




