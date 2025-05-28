# Deployment:

1. Clone the repository
2. Install pnpm 10 globally
`npm install -g pnpm@latest-10`
3. Launch XAMPP - Apache server and MySQL
4. Create homebuilders database under MySQL in phpMyAdmin
5. Create an empty .env file and copy the lines from the root folder of our teams project - do not share these variables!
6. In the root of the builders folder run pnpm i
7. Generate the database tables 
`pnpm run db:generate`
8. Create a folder in ~/Public/streetviewimages
9. Launch the server
`pnpm run dev`