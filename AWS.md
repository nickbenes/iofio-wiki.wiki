
AWS can do a bunch of things, and for the first year of a new account we're part of their "Free Tier" where a lot of the common services are free. For now I plan to use the following:

- S3 (Simple Storage Service, or cloud storage)
  - This will be where we keep files for the "static" part of our website, i.e. the parts where we send the same content to everybody. 
  - The splash page will be here, and so will most of the other pages about iofio that we put up over the next two months.
  - S3 serves content quickly and AWS is good about reliability and security.
  - Free tier gives us 5GB of storage (way more than we'll need for a static site), along with 20K GET requests and 2K PUT requests.
- EC2 (Elastic Cloud Compute, or cloud servers)
  - We'll use this a little bit with the app for a few things:
    - Cache our own version of podcast info rather than always using their API (and possibly exceeding their rate limits)
    - Record usage statistics and similar data in our database
    - Depending on the plugins, we may need to run the donations and other integrations through our server
  - In a few months we'll have a login part of the website for podcasters to manage their donations and see their stats. This "dynamic" content will have to be handled in part by our server rather than just passing static files to the client.
 - If we add chat or other real-time features to the apps in the future, that will also need to be handled by our EC2 server(s).
  - Free tier gives us 750 hrs/mo of t2.micro servers (basically 1 server for the month). That will be fine for the app and probably the dynamic site, too, through most of the year.
- Elastic Beanstalk (managed code deployment)
  - This lets us deploy application code from GitHub straight to an EC2 server, and handles all the messy infrastructure details like starting the server, installing dependencies, setting up firewalls and IP tables, setting environment variables, etc.
  - EB itself is free; AWS charges based on the other resources you use (EC2 servers and S3 storage space for git archives)
- Route 53 (DNS services)
  - I haven't moved much here yet. I bought `iofio.net` on an old AWS account (then realized I should set up a new one to take advantage of Free Tier), which now has its billing linked to the new account. `iofio.com` is actually on DreamHost, but that's another story. Next year when these are up for renewal, I'll transfer to the main AWS account.
  - DNS services are how you tell a URL which server to go to, and also how you do things like point `iofio.com` to your S3 files while `app.iofio.com` points to your EC2 app server.
  - Domain names must be renewed annually, and the cost depends on the top-level domain (`.com`,`.net`,`.io`, or whatever). There is also a fee for transferring to a new DNS host, typically for the same amount as an annual renewal.
  - Route 53 has less expensive domain renewal fees than most places I've seen, and it integrates nicely with the rest of AWS, but there's a $0.50/domain/mo fee plus a few cents based on traffic. Unfortunately, this isn't covered in the Free Tier plan.
