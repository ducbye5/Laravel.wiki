php artisan migrate --path=database/migrations/2020_12_28_094821_add_some_columns_table_tbl_work_planning.php

vendor/laravel/framework/src/llluminate/Database/Migrations/Migrator.php

function getMigrationFiles

sửa 

   return $this->files->glob($path.'/*_*.php'); 

thành 

   return Str::endsWith($path,'.php') ? [$path] : $this->files->glob($path.'/*_*.php');