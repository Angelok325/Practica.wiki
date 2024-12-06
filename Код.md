using Microsoft.VisualBasic.Logging;
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Здоровое_питание
{
    public partial class Enter : Form
    {
        public Enter()
        {
            InitializeComponent();
        }

        private void healthfood_Click(object sender, EventArgs e)
        {


        }

        private void lhealthfood_Click(object sender, EventArgs e)
        {
            this.Hide();
            login loginform = new login();
            loginform.Show();
        }
    }
}
using Microsoft.Win32;
using MySql.Data.MySqlClient;
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Здоровое_питание
{
    public partial class login : Form
    {
        public login()
        {
            InitializeComponent();

            this.passfield.AutoSize = false;
            this.passfield.Size = new Size(this.passfield.Size.Width, 86);
        }


        Point lastPoin;

        private void login_MouseMove(object sender, MouseEventArgs e)
        {
            if (e.Button == MouseButtons.Left)
            {
                this.Left += e.X - lastPoin.X;
                this.Top += e.Y - lastPoin.Y;
            }
        }

        private void login_MouseDown(object sender, MouseEventArgs e)
        {
            lastPoin = new Point(e.X, e.Y);
        }

        private void registrlabel_Click(object sender, EventArgs e)
        {
            this.Hide();
            regist registrForm = new regist();
            registrForm.Show();
        }

        private void button2_Click(object sender, EventArgs e)
        {
            this.Hide();
            home home = new home();
            home.Show();
        }

        private void closebutton_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }

        private void buttonenter_Click(object sender, EventArgs e)
        {
            String loginUser = loginfield.Text;
            String passUser = passfield.Text;


            BD db = new BD();

            DataTable table = new DataTable();

            MySqlDataAdapter adapter = new MySqlDataAdapter();

            MySqlCommand command = new MySqlCommand("SELECT * FROM `users` WHERE 'login' = @ul AND  'pass' = @up", db.getConnection());

            command.Parameters.Add("@ul", MySqlDbType.VarChar).Value = loginUser;
            command.Parameters.Add("@up", MySqlDbType.VarChar).Value = passUser;

            adapter.SelectCommand = command;
            adapter.Fill(table);


            if (table.Rows.Count > 0)
                MessageBox.Show("Yes");
            else
                MessageBox.Show("Пользователь не найден");
        }
    }
}

using MySql.Data.MySqlClient;
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;
using static System.Windows.Forms.DataFormats;

namespace Здоровое_питание
{
    public partial class regist : Form
    {
        public regist()
        {
            InitializeComponent();

            namefield.Text = "Введите имя";
            namefield.ForeColor = Color.Gray;

            surnamefield.Text = "Введите фамилию";
            surnamefield.ForeColor = Color.Gray;

            loginfield.Text = "Введите логин";
            loginfield.ForeColor = Color.Gray;

            passfield.Text = "Введите пароль";
            passfield.ForeColor = Color.Gray;


        }

        Point lastPoin;

        private void regist_MouseMove(object sender, MouseEventArgs e)
        {
            if (e.Button == MouseButtons.Left)
            {
                this.Left += e.X - lastPoin.X;
                this.Top += e.Y - lastPoin.Y;
            }
        }

        private void regist_MouseDown(object sender, MouseEventArgs e)
        {
            lastPoin = new Point(e.X, e.Y);
        }

        private void surnamefield_Enter(object sender, EventArgs e)
        {
            if (surnamefield.Text == "Введите фамилию")
                surnamefield.Text = "";
            surnamefield.ForeColor = Color.Black;
        }

        private void surnamefield_Leave(object sender, EventArgs e)
        {
            if (surnamefield.Text == "")
                surnamefield.Text = "Введите фамилию";
            surnamefield.ForeColor = Color.Black;
        }

        private void namefield_Leave(object sender, EventArgs e)
        {
            if (namefield.Text == "")
                namefield.Text = "Введите имя";
            namefield.ForeColor = Color.Black;
        }

        private void namefield_Enter(object sender, EventArgs e)
        {
            if (namefield.Text == "Введите имя")
                namefield.Text = "";
            namefield.ForeColor = Color.Black;
        }

        private void loginfield_Enter(object sender, EventArgs e)
        {
            if (loginfield.Text == "Введите логин")
                loginfield.Text = "";
            loginfield.ForeColor = Color.Black;
        }

        private void loginfield_Leave(object sender, EventArgs e)
        {
            if (loginfield.Text == "")
                loginfield.Text = "Введите логин";
            loginfield.ForeColor = Color.Black;
        }

        private void passfield_Enter(object sender, EventArgs e)
        {
            if (passfield.Text == "Введите пароль")
                passfield.Text = "";
            passfield.ForeColor = Color.Black;
        }

        private void passfield_Leave(object sender, EventArgs e)
        {
            if (passfield.Text == "")
                passfield.Text = "Введите пароль";
            passfield.ForeColor = Color.Black;
        }

        private void buttonregester_Click(object sender, EventArgs e)
        {
            if (namefield.Text == "Введите имя")
            {


                MessageBox.Show("Введите имя");
                return;
            }


            if (surnamefield.Text == "")
            {

                MessageBox.Show("Введите фамилию");
                return;
            }

            if (isuserExists())
                return;

            BD bd = new BD();
            MySqlCommand command = new MySqlCommand("INSERT INTO `users` (`login`, `pass`, `name`, `surname`) VALUES (@login, @pass, @name, @surname);", bd.getConnection());

            command.Parameters.Add("@login", MySqlDbType.VarChar).Value = loginfield.Text;
            command.Parameters.Add("@pass", MySqlDbType.VarChar).Value = passfield.Text;
            command.Parameters.Add("@namen", MySqlDbType.VarChar).Value = namefield.Text;
            command.Parameters.Add("@username", MySqlDbType.VarChar).Value = surnamefield.Text;


            bd.openConnection();

            if (command.ExecuteNonQuery() == 1)
                MessageBox.Show("Аккаунт был создан");
            else
                MessageBox.Show("Аккаунт не был создан");

            bd.closeConnection();
        }


        public Boolean isuserExists()
        {

            BD db = new BD();

            DataTable table = new DataTable();

            MySqlDataAdapter adapter = new MySqlDataAdapter();

            MySqlCommand command = new MySqlCommand("SELECT * FROM `users` WHERE 'login' = @ul ", db.getConnection());

            command.Parameters.Add("@ul", MySqlDbType.VarChar).Value = loginfield.Text;

            adapter.SelectCommand = command;
            adapter.Fill(table);


            if (table.Rows.Count > 0)
            {
                MessageBox.Show("Такой логин уже есть, введите другой");
                return true;

            }

            else
                return false;

        }

        private void button1_Click(object sender, EventArgs e)
        {
            this.Hide();
            home home = new home();
            home.Show();
        }

        private void closebutton_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }
    }
}
using MySql.Data.MySqlClient;
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Здоровое_питание
{
    internal class BD
    {
       MySqlConnection connection = new MySqlConnection("datasource=127.0.0.1; port = 3306; username=root; pass=; database=users;");
  
        public void openConnection()
        {
            if (connection.State == System.Data.ConnectionState.Closed)
                connection.Open();
        }


        public void closeConnection()
        {
            if (connection.State == System.Data.ConnectionState.Open)
                connection.Close();
        }


        public MySqlConnection getConnection()
        {
            return connection;
        }
    }
}
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Здоровое_питание
{
    public partial class home : Form
    {
        public home()
        {
            InitializeComponent();
        }

        private void label1_Click(object sender, EventArgs e)
        {
            this.Hide();
            blin blin = new blin();
            blin.Show();
        }

        private void label2_Click(object sender, EventArgs e)
        {
            this.Hide();
            tvr tvr = new tvr();
            tvr.Show();
        }

        private void label3_Click(object sender, EventArgs e)
        {
            this.Hide();
            omlet omlet = new omlet();
            omlet.Show();
        }

        private void closebutton_Click(object sender, EventArgs e)
        {
            Application.Exit();
        }
    }
}
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Здоровое_питание
{
    public partial class blin : Form
    {
        public blin()
        {
            InitializeComponent();
        }

        private void label1_Click(object sender, EventArgs e)
        {
            this.Hide();
            home home = new home();
            home.Show();
        }
    }
}

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Здоровое_питание
{
    public partial class tvr : Form
    {
        public tvr()
        {
            InitializeComponent();
        }

        private void label1_Click(object sender, EventArgs e)
        {
            this.Hide();
            home home = new home();
            home.Show();
        }
    }
}

using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Здоровое_питание
{
    public partial class omlet : Form
    {
        public omlet()
        {
            InitializeComponent();
        }

        private void label1_Click(object sender, EventArgs e)
        {
            this.Hide();
            home home = new home();
            home.Show();
        }
    }
}



