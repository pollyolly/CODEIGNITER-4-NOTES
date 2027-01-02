# CODEIGNITER-NOTES

### Running Local Development
```
$php spark serve --port 8899
```
### Change Writable Permission
```
$chmod -R 777 writable
```
### Unable to call views and controllers
In .env change the CI_ENVIRONMENT to development
```
#CI_ENVIRONMENT = production
CI_ENVIRONMENT = development
```
### Nginx Config
```
server {
        listen 8811;
        server_name localhost 127.0.0.1;
        root /opt/homebrew/var/www/codeigniter_login/public;
        #index index.php index.html index.htm;
        index index.php;
        #file upload
        client_max_body_size 10M;
        client_body_buffer_size 10M;     

        access_log /opt/homebrew/var/log/nginx/default_access.log;
        error_log  /opt/homebrew/var/log/nginx/default_error.log debug;

        #secure php file
        location / {
                        try_files $uri $uri/ /index.php$is_args$args;
                        #try_files $uri $uri/ /index.php?$query_string;
        }

        error_page 404 /index.php;

        location ~ \.php$ {
        #NOTE: You should have "cgi.fix_pathinfo = 0;" in php.ini
                try_files $uri = 404;
                include fastcgi_params;
                fastcgi_intercept_errors on;
                #/opt/homebrew/etc/php/8.2/php-fpm.d/www.conf
                fastcgi_pass 127.0.0.1:9000; #Hombrew php-fpm
                fastcgi_param  SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
        
        location ~ /\. {
                deny all;
        }
}
```
### Session Sets
Controller
```
$msg = array('success'=>'Successfully registered! '.$username);
session()->setFlashdata('form_msg', $msg['success']); //This will removed when page Refresh
session()->setTempdata('form_msg', $msg['success'], 60); //This will not removed when page Refresh the Web Page until 60sec
```
```
session()->set('isLoggedIn', True); //Set session

public function logout(){
        $session = session();
        if($session->has('isLoggedIn')){ //Check set session
                $session->remove('isLoggedIn'); //Destroy selected session
        }   
        $session->destroy(); //Destroy all session of CURRENT USER, flashdata and tempdata
}
```
Views
```
<?= session()->getFlashdata('form_msg') ?>
<?= session()->getTempdata('form_msg') ?>
<?= form_open('users_add') ?>
<?= form_close() ?>
```
### Middleware or Filter
Filter is the Middleware in Codeigniter 4
```
$php spark make:filter AuthFilter

//or Create this manually just copy the "use" files.
```
```
<?php

namespace App\Filters;

use CodeIgniter\Filters\FilterInterface;
use CodeIgniter\HTTP\RequestInterface;
use CodeIgniter\HTTP\ResponseInterface;

class AuthFilter implements FilterInterface
{
    public function before(RequestInterface $request, $arguments = null)
    {
        // Redirect unauthenticated users before the controller executes
        if(!session()->get('isLoggedIn')){
                return redirect()->to('/')->with('error', 'Please login first.');
        }
    }

    public function after(RequestInterface $request, ResponseInterface $response, $arguments = null)
    {
        // Optional: Modify the response or log data after execution
    }
}
```
### Important Redirects 
https://codeigniter.com/user_guide/outgoing/response.html
```
//This will return to view with $data that can be used in forms

$data = array('data' => 'sample', 'query_data' => $query_data);
return view('members_add', $data); 

/* 
 * This will Retain Inputs and Variable when redirect/return back to your Forms/Views
 * This is important when you have variables like $data or query $query_data in 
 * the Forms/Views to prevent Undefined Variables
 */
return redirect()->back()->withInput();

/* 
 * Redirect based in routes.
 * This is used when Re-Selecting values of Forms
 */
return redirect()->to("/members_select/{$id}");
return redirect('member_add');

```
```
//Usually $query_data get Undefined because the data/values of it are removed when return to view
//so you need return redirect()->back()->withInput(); to retain the data/values

<?php foreach($query_data as $data): ?>
<p><?= $data['sample'] ?></p>
<?php endforeach; ?>
```
### Sample .env
```
CI_ENVIRONMENT = development

app.baseURL = 'http://localhost:8811/'

database.default.hostname = localhost
database.default.database = codeigniter_login
database.default.username = root
database.default.password = v68qwiX7Ft!d
database.default.DBDriver = MySQLi
database.default.DBPrefix =
database.default.port = 3306

encryption.key =

#Comment this for session to work
#session.driver = 'CodeIgniter\Session\Handlers\FileHandler'
#session.savePath = null

logger.threshold = 4
```
### Sample Demo
app/Controllers/Demo.php
```
<?php

namespace App\Controllers;

use App\Models\DemoModel;

class Demo extends BaseController
{
    public function index(): string
    {   
        $model = new DemoModel();
        $members = $model->getMembers();
        $data = array(
            'members' => $members
        );  
        return view('demo', $data);
    }   
}
```
app/Views/demo.php
```
<html>
<head>
    <title>Demo</title>
</head>
<body>
<ul>
<?php
//echo "<p>Demo Page</p>";
foreach($members as $data):
?>
<li><?php echo $data['first_name']; ?></li>
<?php endforeach; ?>
</ul>
</body>
</html>
```
app/Config/Routes.php
```
<?php

use CodeIgniter\Router\RouteCollection;

/** @var RouteCollection $routes */
$routes->get('/', 'Home::index');
$routes->get('/demo', 'Demo::index');
```
app/Models/DemoModel.php
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class DemoModel extends Model
{
    public $table = 'members';
    public $primaryKey = 'id';
    public function getMembers(){
        return $this->select('first_name,last_name,date_membership')
              //->where('membership_status','1')
              ->findAll();
    }   
}
```
### To use Database to store Session
```
#Create table session
CREATE TABLE IF NOT EXISTS `ci_session` (
    `id` varchar(128) NOT NULL,
    `ip_address` varchar(45) NOT NULL,
    `timestamp` timestamp DEFAULT CURRENT_TIMESTAMP NOT NULL,
    `data` blob NOT NULL,
    KEY `ci_sessions_timestamp` (`timestamp`)
);
```
app/Config/Session.php
```
<?php

namespace Config;

use CodeIgniter\Config\BaseConfig;
use CodeIgniter\Session\Handlers\BaseHandler;
use CodeIgniter\Session\Handlers\DatabaseHandler;

class Session extends BaseConfig
{
    // Change the driver to DatabaseHandler
    public string $driver = DatabaseHandler::class;

    // Set the savePath to your table name
    public string $savePath = 'ci_session';

    // Optional: app/Config/Database.php if not using 'default'
    public ?string $DBGroup = null;
}
```
Call in URL
```
http://localhost:8811/demo
```
### To use Authentication Filter by Routes
Install AuthFilter
```
php spark make:filter AuthFilter
```
app/Controller/Login.php
```
//Set Session
public function index(): string
{   
    session()->set('isLoggedIn', True); //False
    return view('login');
} 
```
app/Filters/AuthFilter.php
```
    public function before(RequestInterface $request, $arguments = null)
    {   //Add this line
        if(!session()->get('isLoggedIn')){
            return redirect()->to('/login')->with('error', 'Please login first.');
        }   
    }
```
app/Config/Filters.php
```
    //Add this line
    public array $aliases = [ 
        'auth'          => \App\Filters\AuthFilter::class
    ];
```
app/Config/Routes.php
```
$routes->get('/users', 'Users::index', ['filter'=>'auth']);
```
Increase Session time
```
app/Config/Session.php

//public int $expiration = 7200;
public int $expiration =14400;

etc/php/8.2/php.ini

session.gc_maxlifetime = 14400
```
### CSRF
Form 
```
<?= form_open_multipart('members_add') ?>
<?= csrf_field() ?>
<?= form_close() ?>
```
app/Config/Filters.php
```
    public array $globals = [ 
        'before' => [
            // 'honeypot',
                'csrf' => ['except' => ['members_add']],
            // 'invalidchars',
        ],  
        'after' => [
            // 'honeypot',
            // 'secureheaders',
        ],  
    ]; 
```
### For File upload
php.ini:
opt/homebrew/etc/php/8.2/php.ini
```
Then check:
Check php.ini if configuration is applied http://localhost/phpinfo.php
```
```
upload_max_filesize = 10M
post_max_size = 10M
max_input_time = 300
max_execution_time = 300
memory_limit = 700M
```
Nginx
```
server {
    client_max_body_size 10M;
    client_body_buffer_size 10M;  
}
```
```
$brew services restart nginx  
$brew services restart php
```
php.ini changes does not reflected in web http://localhost/phpinfo.php
```
Shutdown or Restart your Macbook Air
```
Form in Codeigniter
```
<?= form_open_multipart('members_add') ?>
        <label>Attachment</label>
        <input type="file" name="member_file" >
<?= form_close() ?>
```
Route in Codeigniter
```
$routes->post('members_add', 'MembersAdd::addMembers');
```
Codeigniter file upload
```
<?php

namespace App\Controllers;

use App\Models\MembersModel;
use App\Models\StatusModel;
use CodeIgniter\I18n\Time;


class MembersAdd extends BaseController
{
    protected $helpers = ['form'];
    public function index(){
        $model = new StatusModel();
         $data = array(
            'statuses' => $model->getStatus()
        );
        return view('members_add', $data);
    }
    public function addMembers(){
        $model = new MembersModel();
        $rules = [
            'firstname' => 'required|alpha_space|max_length[50]',
            'lastname' => 'required|alpha_space|max_length[50]',
            'date_membership' => [
                     'rules' => 'required',
                     'errors' => [
                          'required' => 'The date membership field is required.'
                     ]
            ],
            'member_file' => [
                  'label' => 'Attachment',
                  'rules' => [
                    //'required', //Does not work with file
                    'uploaded[member_file]', //This is the "required" in file
                    'max_size[member_file, 10000]', //Max 10MB
                    'ext_in[member_file,jpg,png,jpeg,pdf]'
                  ],
                  //Required does not work with file
                   'errors' => [
                    //  'required' => 'Please select an attachment!', //Does not work with file
                        'uploaded' => 'Please select an attachment!',
                        'ext_in' => 'The attachment does not have valid extension!.',
                        'mime_in'  => 'Only JPG, PNG, JPEG, and PDF formats are allowed.',
                        'max_size' => 'File size must not exceed 10MB.',
                   ]
              ],
            'status' => 'required|numeric'
        ];
       if(!$this->validate($rules)){
            //return view('members_add');
            return redirect()->back()->withInput(); //Retain inputs
        }

        $firstname          = $this->request->getPost('firstname');
        $lastname           = $this->request->getPost('lastname');
        $date_membership    = $this->request->getPost('date_membership');
        $file               = $this->request->getFile('member_file');
        $status             = $this->request->getPost('status');

        $parsed_date = $this->parseDate($date_membership);

        $uploaddata = $this->uploadFile($file);
        $members = $model->addMembers($firstname, $lastname, $parsed_date, $uploaddata['file_name'],$uploaddata['file_link'], $status);
        if($members) {
            session()->setFlashdata('form_msg', 'Successfully added member!');
            //return view('members_add');
            return redirect()->back()->withInput(); //Retain inputs
        }
        session()->setFlashdata('form_msg', 'Failed to add a member!');
        //return view('members_add');
        return redirect()->back()->withInput(); //Retain inputs
    }
    public function parseDate($date){
            $time = Time::parse($date, 'UTC')->setTimezone('Asia/Manila');
            //https://codeigniter.com/user_guide/libraries/time.html
            //$time->setTimezone('Europe/London'); //Converted to new instance / converted to new Timezone
            $converted_time = $time->format('Y-m-d');
        return $converted_time;
    }
    public function uploadFile($file){
            if($file->isValid() && !$file->hasMoved()){
                $newName = $file->getRandomName(); //prevent overwrite
                $file->move(FCPATH . 'uploads', $newName); //public/uploads/ //Public documents
                $publicpath = 'uploads/' . $newName;
                $filename = $file->getClientName();
                //$privatepath = $file->store(); //wriable/uploads/ for Private documents requires login
                return array(
                    'file_name' => $filename,
                    'file_link' => $publicpath
                );
            }
    }
}
```
### Using TCPDF 
Install tcpdf
```
$composer require tecnickcom/tcpdf
```
Issue: Com\Tecnick\Pdf\Font\Exception unable to read file: helvetica.json
```
Fix:
$php codeigniter_app/vendor/tecnickcom/tc-lib-pdf-font/util/build_fonts.php

This will create "target/" folder for generated fonts: 
codeigniter_app/vendor/tecnickcom/tc-lib-pdf-font/target/  
```
Link for get member list
```
<a href="/get_member_list">Get Member List</a>
```
Route in Codeigniter
```
$routes->get('/get_member_list', 'Report::getMemberlist');
```
In Codeigniter 4

Report.php
```
<?php

namespace App\Controllers;

use App\Models\ReportModel;

use TCPDF;

class Report extends BaseController
{
    public function index()
    {
        return view('report');
    }
    public function getMemberlist(){
        $model = new ReportModel();
        // Initialize TCPDF
        $pdf = new TCPDF(PDF_PAGE_ORIENTATION, PDF_UNIT, PDF_PAGE_FORMAT, true, 'UTF-8', false);

        // Set document information
        $pdf->SetCreator(PDF_CREATOR);
        $pdf->SetAuthor('John Mark');
        $pdf->SetTitle('Member List');

        // Remove default header/footer if not needed
        $pdf->setPrintHeader(false);
        $pdf->setPrintFooter(false);

        // Set margins and auto page breaks
        $pdf->SetMargins(15, 15, 15);
        $pdf->SetAutoPageBreak(true, 15);

        // Set font and add a page
        $pdf->SetFont('helvetica', '', 12);
        $pdf->AddPage();

        // Add HTML content (or render a CI4 view)
        //$html .= ""; //Multiple $html .= "" Concat of string is not allowed
        //<tr><tr> //Missing slash </tr> will not print the table border properly  
        $html = "<h1 style='text-align:center;'>Members List</h1>
                <table border='1' cellpadding='4'>
                <thead>
                    <tr>
                        <th>Firstname</th>
                        <th>Lastname</th>
                        <th>Date Membership</th>
                        <th>Membership Status</th>
                    </tr>
                </thead>
                <tbody>";
        $members = $model->getMembers();
        foreach($members as $data){
                $html .="<tr>
                            <td>". $data['first_name']. "</td>
                            <td>". $data['last_name']. "</td>
                            <td>". $data['date_membership']. "</td>
                            <td>". $data['status']. "</td>
                        </tr>"; 
        }   
        $html .= "</tbody></table>";
       
        $pdf->writeHTML($html, true, false, true, false, '');

        // Set the response content type to PDF so the browser renders it properly
        $this->response->setContentType('application/pdf');

        // Output the PDF ('I' = inline in browser, 'D' = force download)
        $pdf->Output('report.pdf', 'I');    
        die();
    }
}
```
ReportModel.php
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class ReportModel extends Model
{
    public function getMembers($status){
            $db = db_connect();
            $query = $db->query("SELECT
                members.first_name,
                members.last_name,
                members.date_membership,
                members.file_link,
                members.file_name,
                status.status
                FROM members as members
                INNER JOIN status as status
                ON status.id = members.membership_status
                WHERE members.membership_status = {$status};
                "
            );
            //return $query->getResult('array'); //Recommended to use php performance
            //Can process millions of records
            while($row = $query->getUnbufferedRow('array')){
                yield $row;
            }
    }

    public function getUsers($status){
            $db = db_connect();
            $query = $db->query("SELECT
                user_login.user_name,
                user_login.user_firstname,
                user_login.user_lastname,
                status.status
                FROM user_login as user_login
                INNER JOIN status as status
                ON status.id = user_login.user_status
                WHERE user_login.user_status = {$status}
            ");
            return $query->getResult('array');
    }
}
```
### Sample Class Model
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class MembersModel extends Model
{
        public $table = 'members'; //Main Table. Only single table accepted cannot be an Array
        public $primaryKey = 'id';
        public $allowedFields = ['first_name', 'last_name', 
                        'date_membership', 'membership_status', 'file_link', 'file_name']; //Allow insert and update. Delete works independently
        public function getMembers(){
                        return $this->select(
                                        'members.id,
                                        members.first_name,
                                        members.last_name,
                                        members.date_membership,
                                        members.file_link,
                                        members.file_name,
                                        status.status')
                          ->join('status', 'status.id = membership_status', 'inner')    
          //->where('membership_status','1')
                          ->orderBy('members.id', 'DESC')
                          ->findAll();
        }
        public function selectMembersid($id){
            return $this->select(
                    'members.id,
                    members.first_name,
                    members.last_name,
                    members.date_membership,
                    members.file_link,
                    members.file_name,
                                        status.status,
                                        status.status_id')
              ->join('status', 'status.id = membership_status', 'inner')
                  ->where('members.id', $id)
              ->orderBy('members.id', 'DESC')
              ->findAll();
    }
    public function addMembers(
                $first_name,
                $last_name,
                $date_membership,
                $file_name,
                $file_link,
                $membership_status
        ){
                $data = array(
                        'first_name' => $first_name,
                        'last_name' => $last_name,
                        'date_membership' => $date_membership,
                        'file_name' => $file_name,
                        'file_link' => $file_link,
                        'membership_status' => $membership_status
                );
                return $this->insert($data, false); //false: return true or false
        }
}
```
### Analytics with Morris Js
/Views/analytics.php
```
<html>
<head>
    <title>Analytics</title>
</head>
<body>
     <?= $this->include('custom_views/header') ?>
        <p style="margin-left:50px;">
            <a href="/analyticsmembers">Members</a>
        </p>
        <div id="memberschart" style="height: 250px;margin-left:50px;margin-right:50px;"></div>
        <p style="margin-left:50px;">
            <a href="/analyticsusers">Users</a>
        </p>
        </div>
        <div id="userschart" style="height: 250px; margin-left:50px;margin-right:50px;"></div>
     <?= $this->include('custom_views/footer') ?>
</body>
<script>
const memberschart = new Morris.Line({
    element: 'memberschart',
    data: [],         
    xkey: 'year',
    ykeys: ['total'],
    labels: ['Total']
});
fetch('<?php echo base_url('/analyticsmembers') ?>')
.then(response => response.json())
.then(parseData => {
    memberschart.setData(parseData);
});
 
const userschart = new Morris.Line({
  element: 'userschart',
  data: [],
  xkey: 'year',
  ykeys: ['total'],
  labels: ['Total']
});

fetch('<?php echo base_url('/analyticsusers') ?>')
.then(response => response.json())
.then(parseData => {
    userschart.setData(parseData);
});
</script>
</html>
```
/Config/Routes.php
```
$routes->get('/analytics', 'Analytics::index');
$routes->get('/analyticsmembers', 'Analytics::getMembersAnalytics');
$routes->get('/analyticsusers', 'Analytics::getUsersAnalytics');
```
/Controller/Analytics.php
```
<?php
namespace App\Controllers;

use App\Models\AnalyticsModel;

class Analytics extends BaseController
{
    public function index()
    {   
        return view('analytics');
    }   
    public function getMembersAnalytics(){
        $model = new AnalyticsModel();
        $data = $model->getMembersarray();
        //var_dump(json_encode($data)); die();
        //return json_encode($data); //Getting extra error even without errors
        return $this->response->setJSON($data); //Use this to clear all errors
    }   
    public function getUsersAnalytics(){
        $model = new AnalyticsModel();
        $data = $model->getUsersarray();
        return $this->response->setJSON($data);
    }   
}
```
/Models/AnalyticsModel.php
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class AnalyticsModel extends Model
{
    public function getMembersarray(){
            $db = db_connect();
            //YEAR() does not work on MM-DD-YYYY. Correct is YYYY-MM-DD
            $query = $db->query("SELECT 
                YEAR(members.date_membership) as year,
                COUNT(*) as total
                FROM members as members
                INNER JOIN status as status
                ON status.id = members.membership_status
                GROUP BY YEAR(members.date_membership);
                ");
            // WHERE members.membership_status = {$status}; 
            return $query->getResult('array');
    }   
    
    public function getUsersarray(){
            $db = db_connect();
            $query = $db->query("SELECT
                YEAR(user_login.user_joindate) as year,
                COUNT(*) as total
                FROM user_login as user_login
                INNER JOIN status as status
                ON status.id = user_login.user_status
                GROUP BY YEAR(user_login.user_joindate);
                ");
                // WHERE user_login.user_status = {$status}
            return $query->getResult('array');
    }   
}
```
### Sample Update Form
/View/members_update.php
```
<html>
    <head>
        <title>Update Members</title>
    </head>
    <body>
        <?= $this->include('custom_views/header') ?>
        <?= validation_list_errors() ?>
        <?= session()->getFlashdata('form_msg') ?>
        <?= form_open_multipart('members_update') ?>
        <?= csrf_field() ?>
        <input type="hidden" name="id" value="<?= set_value('id', $id ?? '') ?>">
        <label>Firstname</label>
        <input type="text" name="firstname" value="<?= set_value('firstname', $firstname ?? '') ?>">
        <br>
        <label>Lastname</label>
        <input type="text" name="lastname" value="<?= set_value('lastname', $lastname ?? '') ?>">
        <br>
        <label>Date Membership</label>
        <input type="date" name="date_membership" value="<?= set_value('date_membership', $date_membership ?? '') ?>">
        <br>
        <p>Current File: <?= set_value('file_name', $file_name ?? '') ?></p>
        <input type="hidden" name="file_name" value="<?= set_value('file_name', $file_name ?? '') ?>">
        <input type="hidden" name="file_link" value="<?= set_value('file_link', $file_link ?? '') ?>">
        <label>Replace Attachment</label>
        <input type="file" name="member_file">
        <br>
        <label>Status</label>
        <select name="status" id="status">
            <?php foreach($statuses as $status): ?>
                <?php if($status['id'] == $status_id){ ?>
                    <option value="<?= $status['id'] ?>" selected> <?= $status['status'] ?></option>
                <?php } else { ?>
                    <option value="<?= $status['id'] ?>"> <?= $status['status'] ?></option>
                <?php } ?>
            <?php endforeach; ?>
        </select>
        <br>
        <button type="submit">Update Members</button>
        <?= form_close() ?>  
    </body>
    <script src="https://code.jquery.com/jquery-4.1.0.min.js"></script>
    <script>
    /* $(document).ready(function(){
        $('#status').one('change', function() {
            $(this).find('option:first').remove();
        }); 
    });*/
    </script>
</html>
```
/Config/Routes.php
```
//https://codeigniter.com/user_guide/incoming/routing.html

$routes->post('/members_update', 'MembersUpdate::updateMembers');
$routes->get('/members_select/(:num)', 'MembersUpdate::selectMembers/$1');
```
/Controller/MembersUpdate.php
```
<?php
namespace App\Controllers;

use App\Models\MembersModel;
use App\Models\StatusModel;
use CodeIgniter\I18n\Time;

class MembersUpdate extends BaseController
{
    protected $helpers = ['form'];
    public function index(){
        return view('members_update');
    }
    public function selectMembers($id){
        $model = new MembersModel();
        $model2 = new StatusModel();
        $members = $model->selectMembersid($id);
        $datas = array();
        $statuses = $model2->getStatus();
        foreach($members as $data) {
            $datas = array(
                'id' => $data['id'],
                'firstname' => $data['first_name'],
                'lastname' => $data['last_name'],
                'date_membership' => $data['date_membership'],
                'file_name' => $data['file_name'],
                'file_link' => $data['file_link'],
                'status' => $data['status'],
                'status_id' => $data['status_id'],
                'statuses' => $statuses
            );  
        }   
        return view('members_update', $datas);
    } 
public function updateMembers(){
        $model = new MembersModel();
        $rules = [ 
            'id' => 'required|numeric',
            'firstname' => 'required|alpha_space|max_length[50]',
            'lastname' => 'required|alpha_space|max_length[50]',
            'date_membership' => [
                     'rules' => 'required',
                     'errors' => [
                          'required' => 'The date membership field is required.'
                     ]   
            ],  
            'member_file' => [
                  'label' => 'Attachment',
                  'rules' => [
                    //'required', //Does not work with file
                    //'uploaded[member_file]', //This is the "required" in file
                    'max_size[member_file, 10000]', //Max 10MB
                    'ext_in[member_file,jpg,png,jpeg,pdf]'
                  ],
                  //Required does not work with file
                   'errors' => [
                    //  'required' => 'Please select an attachment!', //Does not work with file
                        //'uploaded' => 'Please select an attachment!',   
                        'ext_in' => 'The attachment does not have valid extension!.',
                        'mime_in'  => 'Only JPG, PNG, JPEG, and PDF formats are allowed.',
                        'max_size' => 'File size must not exceed 10MB.',
                   ]
            ],
            'file_link' => 'required',
            'status' => 'required|numeric'
        ];

        if(!$this->validate($rules)){
                //return view('members_update');
                return redirect()->back()->withInput(); //Retain inputs
        }
        $id                 = $this->request->getPost('id');
        $firstname          = $this->request->getPost('firstname');
        $lastname           = $this->request->getPost('lastname');
        $date_membership    = $this->request->getPost('date_membership');
        $file               = $this->request->getFile('member_file');
        $file_name          = $this->request->getPost('file_name');
        $file_link          = $this->request->getPost('file_link');
        $status             = $this->request->getPost('status');

        $parsed_date = $this->parseDate($date_membership);

        $uploaddata = $this->replaceFile($file, $file_link);

        $filename_update = (isset($uploaddata['file_name']) && !empty($uploaddata['file_name'])) ? $uploaddata['file_name'] : $file_name;
        $filelink_update = (isset($uploaddata['file_link']) && !empty($uploaddata['file_link'])) ? $uploaddata['file_link'] : $file_link;

        $members = $model->updateMembers($id, $firstname, $lastname, $parsed_date, $filename_update,$filelink_update,$status);
        if($members) {
            session()->setFlashdata('form_msg', 'Successfully updated member!');
            //return view('members_update');
            //return redirect()->back()->withInput(); //Retain inputs
            return redirect()->to("/members_select/{$id}");
        }
        session()->setFlashdata('form_msg', 'Failed to update a member!');
            //return view('members_update');
            return redirect()->back()->withInput(); //Retain inputs
    }
    public function parseDate($date){
            $time = Time::parse($date, 'UTC')->setTimezone('Asia/Manila');
            //https://codeigniter.com/user_guide/libraries/time.html
            //$time->setTimezone('Europe/London'); //Converted to new instance / converted to new Timezone
            $converted_time = $time->format('Y-m-d');
        return $converted_time;
    }
    public function replaceFile($file, $file_link){
            if($file->isValid() && !$file->hasMoved()){
                $this->removeFile($file_link);

                $newName = $file->getRandomName(); //prevent overwrite
                $file->move(FCPATH . 'uploads', $newName); //public/uploads/ //Public documents
                $publicpath = 'uploads/' . $newName;
                $filename = $file->getClientName();
                //$privatepath = $file->store(); //wriable/uploads/ for Private documents requires login
                return array(
                    'file_name' => $filename,
                    'file_link' => $publicpath
                );
            }
    }
    public function removeFile($file_link){
        $filename = basename($file_link);
        $filepath = FCPATH . 'uploads/'. $filename;
        if(file_exists($file_link)){
            unlink($filepath);
        }
    }
}
```
/Models/MembersModel.php
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class MembersModel extends Model
{
    public $table = 'members'; //Main Table. Only single table accepted cannot be an Array
    public $primaryKey = 'id';
    public $allowedFields = ['first_name', 'last_name', 
            'date_membership', 'membership_status', 'file_link', 'file_name']; //Allow insert and update. Delete works independently
    public function getMembers(){
            return $this->select(
                    'members.id,
                    members.first_name,
                    members.last_name,
                    members.date_membership,
                    members.file_link,
                    members.file_name,
                    status.status')
              ->join('status', 'status.id = membership_status', 'inner')    
      //->where('membership_status','1')
              ->orderBy('members.id', 'DESC')
              ->findAll();
    }   
    public function selectMembersid($id){
            return $this->select(
                    'members.id,
                    members.first_name,
                    members.last_name,
                    members.date_membership,
                    members.file_link,
                    members.file_name,
                    status.status,
                    status.id as status_id')
              ->join('status', 'status.id = membership_status', 'inner')
              ->where('members.id', $id)
              ->orderBy('members.id', 'DESC')
              ->findAll();
    }
    public function addMembers(
        $first_name,
        $last_name,
        $date_membership,
        $file_name,
        $file_link,
        $membership_status
    ){
        $data = array(
            'first_name' => $first_name,
            'last_name' => $last_name,
            'date_membership' => $date_membership,
            'file_name' => $file_name,
            'file_link' => $file_link,
            'membership_status' => $membership_status
        );
        return $this->insert($data, false); //false: return true or false
    }
    public function updateMembers(
        $id,
        $first_name,
        $last_name,
        $date_membership,
        $file_name,
        $file_link,
        $membership_status
    ){
        $data = array(
            'first_name' => $first_name,
            'last_name' => $last_name,
            'date_membership' => $date_membership,
            'file_name' => $file_name,
            'file_link' => $file_link,
            'membership_status' => $membership_status
        );
        return $this->update($id, $data); //return true or false
    }
    public function deleteMembers($id){
            $this->delete($id);
            return ($this->db->affectedRows() > 0); //return true or false
    }
}
```
/Models/StatusModel.php
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class StatusModel extends Model
{
    public $table = 'status';
    public $primaryKey = 'id';
    public function getStatus(){
        return $this->select('id, status')->findAll();
    }   
}
```
### DataTable
DataTable Server Side
```
Server Side is only good for Per Column Data like Excel.
Not Good to use when we use string manipulation like CONCAT, DATETIME formats etc.
Use the Basic DataTable without Server Side for complicated String Manipulation.
```
```
Pagination is automatic.It is Paginated from client to Serverside request.
We do not need to create custom pagination in backend. 
You can check in chrome Inspect->Network the request per page.
```
Views/membershipplan_list.php 
```
html>
    <head>
        <title>Membership Plan List</title>
    </head>
<body>
    <?= $this->include('custom_views/header') ?>
    <table id="membershipplanTable" class="display">
        <thead>
        <tr>
            <th>Id</th>
            <th>Membership Plans</th>
            <th>Membership Price</th>
            <th>Membership Plan Status</th>
            <th>Actions</th>  <!-- Extra non-queried column -->
        </tr>
        </thead>
        <tbody>
        </tbody>
    </table>
    <?= $this->include('custom_views/footer') ?>
</body>

<script>
$(document).ready(function(){
        let csrfName = '<?= csrf_token() ?>';
        let csrfHash = '<?= csrf_hash() ?>'; 

        //Add 2nd thead tr for extra inputs
        $('#membershipplanTable thead tr')
            .clone(true)
            .addClass('filters')
            .appendTo('#membershipplanTable thead');
        
        $('#membershipplanTable').DataTable({
            pageLength: 10, 
            stateSave: true, //Stay on the current page even Refreshed or Updated
            columnDefs: [
                { className: 'dt-body-left', targets: '_all' }, //Move tbody column title and input to left
                { className: 'dt-head-left', targets: '_all' }, //Move thead column title and input to left
                {targets: 0,visible:false, searchable:false}, //Hide Id Column
                {targets: '_all', orderSequence: ['asc', 'desc', '']} //Fix ajax error when clicking Sorting on 3rd Click       
            ],
            order: [[0, 'desc']], //Order Id Column
            processing: true,
            serverSide: true, 
            ajax: {
                url: '<?= base_url('/membershipplan_get_list') ?>',
                type: 'POST',
                data: function(d){
                        d[csrfName] = csrfHash; //Attach csrf token
                },
                dataSrc: function(json){
                    csrfHash = json.csrf_hash; //Refresh csrf for next request
                    return json.data;
                }
            },
            columns: [
                {data: 'id'},
                {data: 'membership_plans'},
                {data: 'membership_price'},
                {data: 'status'},
                //{data: 'membership_plan_status'}
                { //Non query column in datatable
                    data:null,
                    orderable: false,
                    searchable: false,
                    render: function(data, type, row){
                        return `
                        <a href="/membershipplan_update/${row.id}">Update</a> |
                        <a href="/membershipplan_delete/${row.id}">Delete</a>
                        `;
                    }
                }
            ],
            //Restart only the sorting when page refresh
            stateLoadParams: function(settings, data){
                data.order = [[0, 'desc']]; //Sort by Id (Hidden Column) when refresh
            },
            initComplete: function() {
                let api = this.api();
                const state = api.state.loaded();
                //Column 0,1,2
                api.columns([0,1,2]).eq(0).each(function(colIdx) {
                    let cell = $('.filters th').eq($(api.column(colIdx).header()).index());
                    let title = $(cell).text();
                    $(cell).html('<input type="text" class="filter-column" placeholder="Search ' + title + '" />');
                    
                    //Save state of inputs, so values in thead inputs will not removed when refresh
                    const input = $('input', cell);
                        if(state && state.columns[colIdx].search.search) {
                            input.val(state.columns[colIdx].search.search);
                        }

                    // Trigger search on keyup with a slight debounce
                    let typingTimer;
                    $('input', cell).on('keyup change clear', function(d) {
                        clearTimeout(typingTimer);
                        let val = this.value.trim(); //Remove external white spaces when searching
                        typingTimer = setTimeout(function() {
                        if (api.column(colIdx).search() !== val) {
                            api.column(colIdx).search(val).draw();
                        }
                        }, 500); // 300ms delay prevents flooding the server
                    });
                });
                //Column 3
                api.columns([3]).every(function(){
                    let column = this;
                    let select = document.createElement('select');
                    select.id = 'dynamicDropdown';
                    select.add(new Option('All', ''));
                    column.header().replaceChildren(select);

                    //apply listener for user change in value
                    select.addEventListener('change', function(){
                            column.search(select.value, {exact: true}).draw();
                    });
                    //add list of unique sorted options from the column data
                    column.data().unique().sort().each(function(d, j){
                        select.add(new Option(d));
                    });
                    //Listening to table draw()
                    api.table().on('draw.dt', function(){
                            /* ... */
                    });
                    //Save state of Select Value when Page Refresh
                    //Final fix other causing bugs
                    if(state && state.columns[3].search.search){
                        select.value = state.columns[3].search.search;
                        console.log(state.columns[3].search.search);
                        select.addEventListener('change', function(){
                            if(select.value == ''){
                                window.location.reload();
                                setTimeout(() =>{
                                    column.data().unique().sort().each(function(d){
                                        select.add(new Option(d));
                                    });
                                },500);
                            }
                        });
                    }
                });
                //Remove sorting in thead 2nd tr
                $(api.table().header())
                .find('tr:eq(1) th, tr:eq(1) td')
                .off('click.DT keypress.DT')
                .removeClass('sorting sorting_asc sorting_desc');
                //Remove text input in Action
                $('#membershipplanTable thead tr.filters th:last-child .filter-column').remove();
            },
            }); //Datable
    });
</script>
</html>

```
Config/Routes.php
```
$routes->post('/membershipplan_get_list', 'MembershipplanList::getMembershipplanlist');
```
Controller/MembershipplanList.php
```
<?php

namespace App\Controllers;

use App\Models\MembershipplanModel;

class MembershipplanList extends BaseController
{
    public function index()
    {   
        return view('membershipplan_list');
    }   
    public function getMembershipplanlist(){
            $model = new MembershipplanModel();
            $draw = $this->request->getPost('draw');
            $start = $this->request->getPost('start');
            $length = $this->request->getPost('length');
            $searchValue = $this->request->getPost('search')['value'] ?? ''; 

            $orderColumnIndex = $this->request->getPost('order')[0]['column'] ?? 0; //Default to membership_plans.id column
            $orderDir = $this->request->getPost('order')[0]['dir'] ?? 'desc'; //Default to decending
            //Columns should be organized like in the User Interface of Datatable
            $columns = ['membership_plans.id', 'membership_plans.membership_plans', 'membership_plans.membership_price', 'stats2.status'];
            $orderColumn = $columns[$orderColumnIndex] ?? 'membership_plans.id';

            $totalRecords = $model->countAll();

            //Global Search
            //Note: Our query run simultaneously it detects multiple column: Ambiguous and Not unique Alias
            //Thats why need multiple separate Query
            if(!empty($searchValue)) {
                $model->select('
                        membership_plans.id,
                        membership_plans.membership_plans,
                        membership_plans.membership_price,
                        stats1.status')
                        ->join('status stats1', 'stats1.id = membership_plans.membership_plan_status', 'inner');
                //Makesure use a unique alias for "status" column for each query
                //I use alias "stats1" and "stats2"
                 $model->groupStart()
                        ->like('membership_plans.membership_plans', $searchValue)
                        ->orLike('membership_plans.membership_price', $searchValue)
                        ->orLike('stats1.status', $searchValue)
                        ->groupEnd();
            }
            //Per Column Search
            //Note: Our query run simultaneously it detects multiple column: Ambiguous and Not unique Alias
            //Thats why need multiple separate Query
            $columndata = $this->request->getPost('columns');
            $columnSearch = ['membership_plans.id', 'membership_plans.membership_plans', 'membership_plans.membership_price', 'stats3.status'];
            //var_dump($columndata[0]); die();
            if(!empty($columndata)){
                    $model->select('
                        membership_plans.id,
                        membership_plans.membership_plans,
                        membership_plans.membership_price,
                        stats3.status')
                       ->join('status stats3', 'stats3.id = membership_plans.membership_plan_status', 'inner');
                    foreach($columndata as $index => $column){
                        $colSearchValue = $column['search']['value'] ?? '';
                        if(!empty($colSearchValue) && isset($columnSearch[$index])){
                                $model->like($columnSearch[$index], $colSearchValue);
                        }
                    }
            }

            $filteredRecords = $model->countAllResults(false);
            $records = $model->select('
                        membership_plans.id,
                        membership_plans.membership_plans,
                        membership_plans.membership_price,
                        stats2.status')
                    ->join('status stats2', 'stats2.id = membership_plans.membership_plan_status', 'inner')
                    ->orderBy($orderColumn, $orderDir) //$columns are set here for ASC or DESC
                    ->findAll($length, $start);

            return $this->response->setJSON([
                'draw' => $draw,
                'recordsTotal' => $totalRecords,
                'recordsFiltered' => $filteredRecords,
                'data' => $records,
                'csrf_hash' => csrf_hash()
            ]);
    }
}
```
Model/MembershipplanModel.php
```
<?php

namespace App\Models;

use CodeIgniter\Model;

class MembershipplanModel extends Model
{
    public $table = 'membership_plans'; //Main Table. Only single table accepted cannot be an Array
    public $primaryKey = 'id';
    public $allowedFields = ['id', 'membership_plans', 'membership_price', 'membership_plan_status']; //Allow insert and update. Delete works independently
}
```
### Good Tutorial
https://youtu.be/xO-vTpc-VJM?si=WuSxbzWnPRnEzVGf&t=2768
