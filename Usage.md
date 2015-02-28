Welcome to the pnpt wiki!
```php
<?php

class Home extends Pnpt_controller {

    public function __construct() {
        parent::__construct();
        $this->load_model('Mget');
//$this->load_library('mysql');
    }

    function index($id) {
        extract($id);
        $data1['nam'] = 200;
        $data['nam'] = $this->model['Mget']->nam();
        $this->load_view('nam.php', $data);
//$this->load_view('nam1.php',$data1);
        $this->load_function(array('url', 'uri'));
        $this->load_function('url1');
    }

    function thuy() {
        var_dump($this->model['Mget']->thuy());
    }

}

?>
```

tạo controller kế thừa class conntroller, dùng cái gì thì load cái đó, ví dụ bạn load model thì sẽ có 1 mảng load_model với khóa là tên của model đó ví dụ $this->load_model('Mget'); thì mảng $this->model['Mget'] chứa toàn bộ model này

cách làm việc tương tự như CI, sao index.php là controller/function/var1/var2....
mình truyền đối số vào function dạng mảng ví dụ function/var1/var2.... thì đối số của function này chính là mảng chứa các biến var1,var2... vì vậy mà mình dùng extract($id) để giải nén mảng ra
bạn truyền bao nhiêu đối số thì giải nén mảng $id sẽ có bao nhiêu biến tên cố định là $var1,$var2...
để dể hiểu ví dụ tacgia/hcm/100 thì extract($id) sẽ có 2 biến tương ứng là $var1=hcm và $var2=100

function là dạng file php chứa các hàm chức năng được sữ dụng ở toàn cục có 2 chổ chứa 1 chổ ở system chổ còn lại ở application bạn muốn thêm gì thì thì thêm vào 2 chổ này, function là dạng include file nên bạn không cần tạo mà viết thẳng 1 hàm tương tự function thường nó sẽ được load ở toàn cục sài chổ nào cũng được

library là dạng class chức năng, vì vậy bạn thêm thư viện library thì phải thêm dạng class khi thư viện được load nó sẽ return về đối tượng của class đó và chỉ sữ dụng được khi nó đã load, khi load xong thì nó sẽ được mảng $library['tên library load'] lưu đối tượng này lại để dùng

prefix được lưu ở router.config.php dùng để định dạng đuôi cho url web định dạng kiểu gì cũng được

các class chức năng ở library và các function hổ trợ điều chưa có các bạn tự add vào để dể dàng sữ dụng và khai thác tối đa các bộ thư viện mình tự add (do của mình nên có thể dùng dể dàng)

framework chỉ là cái sường nên bạn gắng gì vào cũng được tùy thích

```php
<?php

class Home extends Pnpt_controller {

    public function __construct() {
        parent::__construct();
        $this->load_model('mget');
// $ This-> load_library ('mysql');
    }

    public function index($id) {
        extract($id);
        $Data1['male'] = 200;
        $Data['male'] = $this->model['mget']->male();
        $this->load_view('nam.php', $data);
//$this->load_view('nam1.php',$data1);
        $this->load_function(array('url', 'uri'));
        $this->load_function('url1');
    }

    public function thuy() {
        var_dump($this->model['mget']->thuy());
    }

}
?>
```

create a controller class inherits conntroller, what then load the user, for example, you load model will have one array with key load_model is the name of the model such that $this-> load_model ('mget'); the array $this->model['mget'] contains the entire model

similar to the way the CI, why index.php is the controller / function / var1 / var2 ....
their arguments passed to the function array such function / var1 / var2 .... the argument of this function is the array containing the variables var1, var2 ... so they use extract ($ id) to extract Plate out
how many arguments you pass the array $ id will unpack how many fixed variable name is $ var1, $ var2 ...
for example in regard to intelligibility / hcm / 100, the extract ($ id) will have two variables is $var1=hcm and var2 =100

function is php file contains functions used in global depository 1 2 housing system remains in place application you want to add something, then add the second place, the function should include the file types you do not need create a function that writes straight 1 similar function normally it will be loaded in the wrong place wikis always be

the functional form of class library, so you must add the library to add class form when the library is loaded it will return the object of that class and can only be used when it was loaded, when loaded, it will be array $library ['load library name'] save this object to use

router.config.php prefix is ​​stored in the tail used to format web url whatever format

functions in the class library and the support function that you do not have to manually add to the ease of use and maximum exploitation of the library self-add (because its so easy can be used)

framework is just a delight in what should you try to also get preference