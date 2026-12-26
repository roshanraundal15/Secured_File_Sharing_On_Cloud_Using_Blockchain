# IPFS-QuickVault

A file sharing app that records each file's fingerprint on Ethereum, so anyone can check later that the file has not changed. Files are kept on Google Drive and shared by link.

Despite the name, the current version does not use IPFS. Moving storage from Google Drive to IPFS is the next step.

## How it works

**1. Start the backend**

The Express server connects to MySQL and is ready for uploads.

![Start the backend](https://github.com/user-attachments/assets/99b32b9e-57a6-4089-85b2-462f4739775c)

**2. Connect MetaMask and pick a file**

The user connects a wallet, chooses a file and signs its hash.

![Connect MetaMask and pick a file](https://github.com/user-attachments/assets/a743fa42-7c07-4194-b086-5d4b5110e03c)

**3. The server hashes the file**

It calculates the SHA-256 hash of the file.

![The server hashes the file](https://github.com/user-attachments/assets/f0ca9c91-9bbf-49de-8ec0-efd780b58da6)

**4. The file goes to Google Drive**

Drive returns a link that anyone can open.

![The file goes to Google Drive](https://github.com/user-attachments/assets/e16ef413-105c-494b-bac5-7dc38c4d435a)

**5. Temporary copy**

The copy in `backend/uploads/` is deleted after the upload.

![Temporary copy](https://github.com/user-attachments/assets/e3faadd1-6f2a-4000-8733-ce1e9c073713)

**6. MySQL record**

The file name, link and hash are saved.

![MySQL record](https://github.com/user-attachments/assets/8989670b-486b-45e3-b7e8-7c28a75ec295)

**7. Blockchain record**

The hash and a signature are stored by a smart contract on the Sepolia test network.

![Blockchain record](https://github.com/user-attachments/assets/fc207c2d-3df0-4764-8274-419a2ac27e1f)

**8. Share the link**

The page shows the download link.

![Share the link](https://github.com/user-attachments/assets/30cd8ea9-ad4f-4294-a514-f706b5120136)

## Built with

| Part | Tools |
| --- | --- |
| Frontend | React, Material UI, ethers.js, MetaMask |
| Backend | Node.js, Express, Multer, MySQL, Google Drive API |
| Smart contract | Solidity, Hardhat, Sepolia test network |

## The smart contract

`blockchain/contracts/FileStorage.sol` has three functions:

- `storeFileHash` saves a file's hash and signature. The same hash cannot be saved twice.
- `verifyFile` says whether a hash is recorded, and who recorded it.
- `getFileDetails` returns the owner, signature and time.

## Run it locally

You need Node.js, MySQL, MetaMask, a Google Cloud service account with the Drive API turned on, and a Sepolia wallet that holds test ETH only.

```bash
git clone https://github.com/roshanraundal15/Secured_File_Sharing_On_Cloud_Using_Blockchain.git
cd Secured_File_Sharing_On_Cloud_Using_Blockchain
```

**1. Database**

```sql
CREATE DATABASE securedquickshare;
USE securedquickshare;

CREATE TABLE files (
  id INT AUTO_INCREMENT PRIMARY KEY,
  filename VARCHAR(255) NOT NULL,
  file_url TEXT NOT NULL,
  file_hash CHAR(64) NOT NULL
);

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  username VARCHAR(100) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);
```

**2. Keys.** Create `backend/.env`, and save the service account file as `backend/config/credentials.json`. Never commit either one.

```text
PORT=4000
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=securedquickshare
JWT_SECRET=a_long_random_string
GOOGLE_DRIVE_FOLDER_ID=
ALCHEMY_SEPOLIA_URL=
SEPOLIA_RPC_URL=
PRIVATE_KEY=
CONTRACT_ADDRESS=
```

**3. Smart contract.** Put `ALCHEMY_SEPOLIA_URL`, `SEPOLIA_RPC_URL` and `PRIVATE_KEY` in `blockchain/.env`, deploy, then copy the address into `CONTRACT_ADDRESS`.

```bash
cd blockchain
npm install
npx hardhat run scripts/deploy.js --network sepolia
```

**4. Backend and frontend**, in two terminals:

```bash
cd backend && npm install && node server.js      # http://localhost:4000
cd frontend && npm install && npm start          # http://localhost:3000
```

## Known gaps

- The backend has register and login routes, but uploads do not require a login yet.
- The contract records the server's wallet as the owner, not the user's.
- Anyone with the link can open a file.
