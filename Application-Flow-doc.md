# Application Flow

 * Based on application use we can run a cluster mode in a production environment based on the required system resources.
 * Initialise Cron. We have many options like node-cron, Agenda or system cron job to create cron jobs.
 * We have 1000+ Users so do not fetch all Users at one time.
 * Fetch Users data into Chunk based on counts/some groups like (account/developers/teams).
 * Otherwise the system is too busy to operate all users at one time.
 * Also we need to create a micro service or server less function so during this execution the main thread/process is not blocked.
 * Send data to external service (serverless function/microservices) using transporter like TCP/HTTP, queque mechanism like rabbitMQ/activeMQ.




# On External Service

 * Step 1: Check leave count and calculate salary based on the working day of the user and also calculate additional amount if applied.

 * Step 2: Generate PDF payslip using pdf libs like pdfjs/pdfmake etc.

 * Step 3: Generate email content with payslip attachment.

 * Step 4: Send email to the user. We can use SMTP or any third party email service like Sendgrid/Mailchimp.



# Application Structure 

logs 
- All application logs will be written in this folder.

Src
- app.js
- Main entry point of application.
  
Routes 
- Contains Restful api routes like user, product etc.

controllers 
- Contains all logical code
     1. Agenda
	- Contains cron logic.
     2. User
	- Contains user related logic

lib 
- Contains all types of utility login like validation, database connection, email function, logger, constant, etc

   
Micro service
 - Contains external process with logic of generate payslip and send to user

package.json
- Contains npm libs



# Diagram

[Flow.pdf](https://github.com/vivekthumar1202/payslip-demo/files/9240982/Flow.pdf)


