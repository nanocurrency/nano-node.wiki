Note: `amount` values should always be in RAW.

### Send to an address

    nano:nano_<encoded address>[?][amount=<raw amount>][&][label=<label>][&][message=<message>]

Just the address

    nano:nano_3wm37qz19zhei7nzscjcopbrbnnachs4p1gnwo5oroi3qonw6inwgoeuufdp

Address and an amount (as RAW)

    nano:nano_3wm37qz19zhei7nzscjcopbrbnnachs4p1gnwo5oroi3qonw6inwgoeuufdp?amount=1000

Address and a label

    nano:nano_3wm37qz19zhei7nzscjcopbrbnnachs4p1gnwo5oroi3qonw6inwgoeuufdp?label=Developers%20Fund%20Address

Send to an address with amount, label and message

    nano:nano_3wm37qz19zhei7nzscjcopbrbnnachs4p1gnwo5oroi3qonw6inwgoeuufdp?amount=10&label=Developers%20Fund&message=Donate%20Now

### Representative change

    nanorep:nano_<encoded address>[?][label=<label>][&][message=<message>]

Change to representative with label and message

    nanorep:nano_1stofnrxuz3cai7ze75o174bpm7scwj9jn3nxsn8ntzg784jf1gzn1jjdkou?label=Official%20Rep%202&message=Thank%20you%20for%20changing%20your%20representative%21

### Private Key Import

    nanokey:<encoded private key>[?][label=<label>][&][message=<message>]

### Seed Import

    nanoseed:<encoded seed>[?][label=<label>][&][message=<message>][&][lastindex=<index>]

### Process a JSON blob block
(to be sent as the `block` argument to the RPC call `process`)

    nanoblock:<blob>