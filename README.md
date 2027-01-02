# krtp

<p align="center">
<img alt="krtp: live media over RTP, in Node.js. A panda speaks into a microphone, and five glowing packets carry the sound to a second panda with headphones." src="https://raw.githubusercontent.com/1995parham/krtp/main/.github/assets/banner.webp" width="100%">
</p>

[![npm](https://img.shields.io/npm/v/krtp?style=flat-square&logo=npm&color=A3E635)](https://www.npmjs.com/package/krtp)
[![downloads](https://img.shields.io/npm/dm/krtp?style=flat-square&color=FACC15)](https://www.npmjs.com/package/krtp)
[![test](https://img.shields.io/github/actions/workflow/status/1995parham/krtp/test.yaml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=test)](https://github.com/1995parham/krtp/actions/workflows/test.yaml)
[![Node.js](https://img.shields.io/node/v/krtp?style=flat-square&logo=nodedotjs&logoColor=white&color=5FA04E)](https://www.npmjs.com/package/krtp)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-FB7185?style=flat-square)](https://github.com/1995parham/krtp/blob/main/LICENSE)

Koochooloo RTP (*koochooloo*, کوچولو, is Persian for "tiny") sends and receives RTP, the protocol that carries live audio and video over the network. It follows [RFC 3550](https://www.rfc-editor.org/rfc/rfc3550) and is written in TypeScript for Node.js.

- 🎙️ **A session in one line.** `new Session(port)` opens the port for the data, and the next one for the reports.
- 🌊 **Events, streams or RxJS.** Listen for a `message`, pipe a Node.js stream, or subscribe to an observable.
- 📊 **Sender reports.** It sends and reads the RTCP message that says how many packets and bytes went out.
- 🛡️ **Broken packets do no harm.** A packet that makes no sense is dropped, and your program keeps running.

## Quick start

**1. Install it.** You need Node.js 20 or later, and it is an ES module.

```bash
npm install krtp
```

**2. Save this as `hello.mjs`.** It sends a packet to your own computer, and then a report.

```javascript
import { Session } from "krtp";

const s = new Session(1373);

s.on("message", (packet, from) => {
  console.log(`#${packet.sequenceNumber} from ${from.address}: ${packet.payload}`);
});
s.on("sr", (report) => {
  console.log(`${report.packetCount} packets, ${report.octetCount} bytes sent`);
  s.close();
});

await s.send(Buffer.from("Hello Elahe"));
await s.sendSR();
```

**3. Run it.** The first number is random, as the RFC asks.

```text
$ node hello.mjs
#33747 from 127.0.0.1: Hello Elahe
1 packets, 11 bytes sent
```

To talk to another computer, give its address: `s.send(data, "192.168.73.4")`. Both sides use the same port number.

## Three ways to use it

**Events**, as above. A session emits `message`, `sr`, `error` and `close`.

**Node.js streams**, to pipe a file or a microphone through RTP:

```javascript
import { Session, ReadRTPStream, WriteRTPStream } from "krtp";

const s = new Session(1390);

new ReadRTPStream(s).pipe(process.stdout);

const out = new WriteRTPStream(s, "127.0.0.1");
out.write("Hello Elahe\n");
out.write("I am Parham\n");
```

**RxJS observables**:

```javascript
s.message$.subscribe((packet) => console.log(packet.payload));
s.sr$.subscribe((report) => console.log(report.packetCount));
```

## Good to know

- A session uses two UDP ports: the one you give for RTP, and the next one for RTCP.
- The second argument of `Session` is the payload type, which tells the other side what the data is. It is 95 when you leave it out.
- The timestamp counts seconds since the session started. A real audio or video stream needs the clock of its format, so pass your own as the third argument of `send`.
- Without a listener for `error`, a broken packet is dropped silently. Add one to hear about it.
- Of RTCP, only the sender report is there, without its reception blocks.

`Packet` and `ControlSR` are exported too, when you only want to read or write the bytes. [docs/RTP.md](https://github.com/1995parham/krtp/blob/main/docs/RTP.md) draws both formats bit by bit.

## Development

```bash
npm install
npm test
npm run lint
npm run build
```

Contributions are welcome.

## License

[GPL-3.0](https://github.com/1995parham/krtp/blob/main/LICENSE). The illustration in the banner was made with an image model.
