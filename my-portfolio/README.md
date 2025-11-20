This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, install the dependencies:

```bash
npm install
```

### Windows Users: PowerShell Execution Policy Issue

If you encounter an error like "npm.ps1 cannot be loaded because running scripts is disabled on this system" when running `npm install` or other npm commands in PowerShell, you have several options:

**Option 1: Use Command Prompt (Recommended for most users)**
- Open Command Prompt (cmd.exe) instead of PowerShell
- Navigate to your project directory
- Run your npm commands normally

**Option 2: Use PowerShell with Bypass (No permanent changes)**
```powershell
# Run this command instead of just 'npm install'
powershell -ExecutionPolicy Bypass -Command "npm install"
```

**Option 3: Change Execution Policy for Current User (Requires careful consideration)**
```powershell
# Run PowerShell as Administrator and execute:
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

**Option 4: Use Alternative Package Managers**
```bash
# Using yarn
yarn install

# Using pnpm
pnpm install
```

For more information about PowerShell execution policies, see [Microsoft's documentation](https://go.microsoft.com/fwlink/?LinkID=135170).

### Running the Development Server

After installing dependencies, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.
