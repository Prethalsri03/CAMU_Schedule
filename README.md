# Ex08 CAMU Schedule using Bootstrap
## Date:15.12.2026

## AIM:
To design a responsive and visually appealing CAMU Schedule using Bootstrap.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create Django Admin project.

### Step 3:
Create a New App under the Django Admin project.

### Step 4:
Add the Bootstrap CDN link inside the ```<head>``` section.

### Step 5:
Insert a table element with Bootstrap table classes.

### Step 6:
Construct the complete table.

### Step 7:
Add a header/footer displaying copyright information.

### Step 8:
Publish the website in the LocalHost.

## PROGRAM :
```
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CAMU Schedule</title>

    <!-- Bootstrap CDN -->
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/css/bootstrap.min.css"
          rel="stylesheet">
</head>

<body class="bg-light">

    <div class="container mt-5">

        <h2 class="text-center text-primary mb-4">
            CAMU CLASS SCHEDULE
        </h2>

        <div class="table-responsive">
            <table class="table table-bordered table-striped table-hover text-center">

                <thead class="table-dark">
                    <tr>
                        <th>Day</th>
                        <th>9:00 - 10:00</th>
                        <th>10:00 - 11:00</th>
                        <th>11:00 - 12:00</th>
                        <th>12:00 - 1:00</th>
                    </tr>
                </thead>

                <tbody>
                    <tr>
                        <td>Monday</td>
                        <td>Python</td>
                        <td>Mathematics</td>
                        <td>English</td>
                        <td rowspan="5" class="table-warning">Lunch Break</td>
                    </tr>

                    <tr>
                        <td>Tuesday</td>
                        <td>Java</td>
                        <td>Physics</td>
                        <td>Python Lab</td>
                    </tr>

                    <tr>
                        <td>Wednesday</td>
                        <td>DBMS</td>
                        <td>Mathematics</td>
                        <td>Web Technology</td>
                    </tr>

                    <tr>
                        <td>Thursday</td>
                        <td>Cyber Security</td>
                        <td>Java</td>
                        <td>English</td>
                    </tr>

                    <tr>
                        <td>Friday</td>
                        <td>Python</td>
                        <td>DBMS</td>
                        <td>Web Technology</td>
                    </tr>
                </tbody>

            </table>
        </div>
    </div>

    <footer class="bg-dark text-white text-center p-3 mt-5">
        &copy; 2026 CAMU Schedule. All Rights Reserved.
    </footer>

    <script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.3/dist/js/bootstrap.bundle.min.js"></script>

</body>
</html>
```

## OUTPUT:
<img width="986" height="302" alt="image" src="https://github.com/user-attachments/assets/3f2e4567-06e6-4d8a-b19d-ceffa53142b6" />


## RESULT:
A responsive and visually appealing CAMU Schedule web page using Bootstrap is designed successfully.
