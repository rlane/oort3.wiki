# Sending Bytes on the Radio

```rust
use byteorder::{BigEndian, WriteBytesExt};
let mut msg = vec![];
msg.write_u16::<BigEndian>(0xab);
msg.write_f32::<BigEndian>(1234.0);
send_bytes(&msg);
```

And to receive them:

```rust
if let Some(msg) = receive_bytes() {
    use byteorder::{BigEndian, ReadBytesExt};
    use std::io::Cursor;
    let mut rdr = Cursor::new(&msg);
    debug!("u16: {}", rdr.read_u16::<BigEndian>().unwrap());
    debug!("f32: {}", rdr.read_f32::<BigEndian>().unwrap());
}
```