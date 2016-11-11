<h1> How do I can deploy it on my network? </h1>
  <ol>
    <li>
      <h2>Install needed packages</h2>
        <pre>
$ yum -y install net-snmp net-snmp-utils
$ yum -y install mysql
$ yum -y install epel-release
$ yum -y install rabbitmq-server
$ yum -y install -y python-pip
$ pip install sqlalchemy
$ pip install pymysql
$ pip install celery</pre>
    </li>
    <li>
      <h2>Configure mySQL</h2>
      <ul>
      <li>
      <h3>Login to mysql</h3>
      <pre>$ mysql</pre>
      </li>
      <li>
      <h3>Create database</h3>
      <pre>MariaDB [(none)]> create database traps;</pre>
      </li>
      <li>
      <h3>Create user</h3>
      <pre>
MariaDB [(none)]> CREATE USER 'flap'@'localhost' IDENTIFIED BY 'flapmyport';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON * . traps TO 'flap'@'localhost';
MariaDB [(none)]> GRANT ALL PRIVILEGES ON `traps`.* TO `flap`@`localhost`;
MariaDB [(none)]> FLUSH PRIVILEGES;</pre>
      </li>
    </ul>
    </li>
<li>
<h2>Configure Celery</h2>
<ul><li>Copy https://github.com/celery/celery/blob/3.1/extra/generic-init.d/celeryd into /etc/init.d/celeryd</li>
<li>Make it executable <pre>$ chmod +x /etc/init.d/celeryd</pre></li>
<li>Create /etc/default/celeryd as in example
<pre>
CELERYD_NODES="worker"
CELERY_BIN="/usr/local/bin/celery"
CELERYD_CHDIR="/path/to/folder/containing/tasks/"
CELERYD_OPTS="--time-limit=3000 --concurrency=3 -A tasks"
CELERYD_LOG_FILE="/var/log/celery/%N.log"
CELERYD_PID_FILE="/var/run/celery/%N.pid"
CELERYD_USER="celery"
CELERYD_GROUP="celery"
CELERY_CREATE_DIRS=1
</pre>
</li>
<li>Create user celery <pre>$ sudo useradd -N -M --system -s /bin/bash celery</pre></li>
<li>Create group celery <pre>$ sudo groupadd celery</pre></li>
<li>Add user to the group<pre>$ sudo usermod -g celery celery</pre></li>
</ul>
</li>
    <li>
      <h2>Configure snmptrapd</h2>
      <ul>
        <li>
        <h3>Edit /etc/snmp/snmptrapd.conf</h3>
          <pre>
disableAuthorization yes
sqlMaxQueue 10
sqlSaveInterval 0
outputOption X
traphandle default /usr/local/src/trapharvester/trap_handler.py</pre>
        </li>
        <li>
        <h3>And start <b>snmtrapd</b></h3>
          <pre>
$ sudo snmptrapd -fnLo &</pre>
        </li>
        </ul>
    </li>
    <li>
      <h2>Configure trap harvester</h2>
      <ul>
      <li>
        <h3>Clone this repo to <b>/usr/local/src/trapharvester/</b></h3>
          <pre>
$ cd /usr/local/src
$ git clone http://github.com/Pavel-Polyakov/trapharvester.git
$ cd trapharvester</pre>
       </li>
       <li>
        <h3>Rename <b>config_default.py</b> to <b>config.py</b></h3>
          <pre>
$ mv config_default.py config.py</pre>
        </li>
        <li>
<h3>Edit <b>config.py</b> with your favorite text editor</h3>
<ul>
<li>
Configure it for your mysql database.
<ul>
<li><b>your_username</b>: instead 'flap'</li>
<li><b>your_server</b>: instead 'localhost'</li>
<li><b>your_database</b>: instead 'traps'</li>
</ul>
> If you have configured the database as I described above that there is nothing needed to change

<pre>
DB_URL = 'mysql+pymysql://flap:flapmyport@localhost/traps'
</pre>

</li>
<li>
Change <b>from</b> and <b>to</b> mail-adresses
<pre>
MAIL_FROM = 'trap_harvester@yourdomain.com'
MAIL_TO = ['user_first@yourdomain.com','user_second@yourdomain.com']
</pre>
</li>
<li>
Configure SNMP_COMMUNITY — it's needed for getting description of interface and hostname of device
<pre>
SNMP_COMMUNITY = 'your_SNMP_community'
</pre>
</li>
<li>
This parameter change only if you understand what you do

<i>Flapping interface</i> flaps more then <b>FLAP_THR_COUNT</b> in the last <b>FLAP_THR_MINUTES</b>
<pre>
FLAP_THR_MINUTES = 15
FLAP_THR_COUNT = 20
</pre>
</li>
<li>
Set this variable to <b>True</b> for receive mails in Russian
<pre>
TRANSLATE = False
</pre>
</li>
</ul>
</li>
</ul>
<li>
<h2> Start processess </h2>
<pre>$ sudo service rabbitmq-server start
$ sudo service celeryd start</pre></li></pre>
Or without service just
<pre>
$ /usr/bin/python /bin/celery -A tasks worker</pre>
</li>
</ol>

