# @sgbots/data-anonymiser

[![npm version](https://img.shields.io/npm/v/@sgbots/data-anonymiser.svg)](https://www.npmjs.com/package/@sgbots/data-anonymiser)

Detects and encrypts/decrypts Personally Identifiable Information (PII) in `.parquet`, `.csv`, `.xlsx`, and `.xlsm` files.

## Features

- Detects PII columns using a FastAPI endpoint.
- Encrypts detected columns with a secret key.
- Decrypts previously encrypted files.
- Converts between supported file formats.

## Installation

See the package on [npmjs.com](https://www.npmjs.com/package/@sgbots/data-anonymiser).

```sh
npm install @sgbots/data-anonymiser
```

## Usage

```js
const { encryptFile, decryptFile } = require('@sgbots/data-anonymiser');

(async () => {
  // Encrypt PII columns in a file
  const result = await encryptFile('path/to/data.xlsx');
  console.log('Encrypted columns:', result.colResult);
  console.log('Encrypted file:', result.encryptedFilePath);

  // Decrypt previously encrypted file
  const decrypted = await decryptFile(result.encryptedFilePath);
  console.log('Decrypted columns:', decrypted.decryptedColumns);
  console.log('Decrypted file:', decrypted.decryptedFilePath);
})();
```

## API

### encryptFile(filePath)

Detects PII columns and encrypts them.

- `filePath`: Path to `.csv`, `.xlsx`, `.xlsm`, or `.parquet` file.
- Returns: `{ colResult, encryptedFilePath }`

### decryptFile(filePath)

Decrypts encrypted columns in a file.

- `filePath`: Path to encrypted file.
- Returns: `{ decryptedFilePath, decryptedColumns }`

## License

ISC
