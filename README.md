# CoachMate photo AI

Four small model files that let the CoachMate app read photos on the phone, without the internet. The app downloads them once.

| File | What it does |
|---|---|
| det.onnx | Finds the words in a photo |
| rec.onnx | Reads the words, Latin letters only |
| food.onnx | Suggests which of 169 foods and groceries is in a photo |
| food2.onnx | Knows 865 foods, drinks and groceries, and suggests together with food.onnx |

Data only, no program code. The answers are guesses and can be wrong. Not a medical device, and not for telling medicines apart.

The `voice` folder holds the three files of the coach voice, which lets the app speak English on the phone without the internet, with their licence and notice.

Licences and sources are in LICENSES.md. SHA-256 of each file:

```
d7b32ae5f6d48f3bda84682cef11571d7ad93cbd20b2fd499fec87bdebaff45a  det.onnx
5fb0a62bc4ca98bb91d05c38288725aa41667a49e209789aa41a3605a1c33517  food.onnx
93b845f7fceb9c001391c40ffab764729c1fa5dc7364de267fec013fd9a72782  food2.onnx
63d0963659805f52694d72385664144dd7f33fc882f1d9964eb423e05250d22c  rec.onnx
```
