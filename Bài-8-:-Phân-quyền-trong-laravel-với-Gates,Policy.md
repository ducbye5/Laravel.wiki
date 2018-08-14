# Bài 8 9 10 sẽ sử dụng chung luôn 1 project cho tiện thao tác(xây dựng chức năng posts)

# Demo

- Tạo project mới chạy auth
- Tạo các migration , model, controller sau 

  + php artisan make:model Post -m -c

  + php artisan make:model Role -m -c

  + php artisan make:migration create_role_users_table

- Sửa các file migration như sau : [Tài liệu tham khảo migration](https://allaravel.com/laravel-tutorials/laravel-migration-va-laravel-seeding-quan-ly-phien-ban-database/)

  + file create_posts_table

        Schema::create('posts', function (Blueprint $table) {
            $table->increments('id');
            $table->string('title');
            $table->string('slug')->unique();
            $table->text('body');
            $table->boolean('published')->default(false);
            $table->unsignedInteger('user_id');
            $table->timestamps();
            $table->foreign('user_id')->references('id')->on('users');
        });

  + file create_roles_table

        Schema::create('roles', function (Blueprint $table) {
            $table->increments('id');
            $table->string('name');
            $table->string('slug')->unique();
            $table->jsonb('permissions')->default('{}');
            $table->timestamps();
        });

  + file create_role_users_table

        Schema::create('role_users', function (Blueprint $table) {
            $table->unsignedInteger('user_id');
            $table->unsignedInteger('role_id');
            $table->timestamps();
            $table->unique(['user_id','role_id']);
            $table->foreign('user_id')->references('id')->on('users')->onDelete('cascade');
            $table->foreign('role_id')->references('id')->on('roles')->onDelete('cascade');
        });

- chạy *php artisan migrate*
- Trong *app/User.php*  thêm đoạn code sau

       public function roles()
       {
          return $this->belongsToMany(Role::class, 'role_users');
        }

        /**
        * Checks if User has access to $permissions.
        */
        public function hasAccess(array $permissions) : bool
        {
           // check if the permission is available in any role
           foreach ($this->roles as $role) {
              if($role->hasAccess($permissions)) {
                return true;
              }
           }
         return false;
        }

        /**
        * Checks if the user belongs to role.
        */
        public function inRole(string $roleSlug)
        {
          return $this->roles()->where('slug', $roleSlug)->count() == 1;
        }

- Trong *app/role.php* thêm như sau

        protected $fillable = [
          'name', 'slug', 'permissions',
        ];
        protected $casts = [
          'permissions' => 'array',
        ];

        public function users()
        {
           return $this->belongsToMany(User::class, 'role_users');
        }

        public function hasAccess(array $permissions) : bool
        {
           foreach ($permissions as $permission) {
              if ($this->hasPermission($permission))
                  return true;
           }
         return false;
        }

        private function hasPermission(string $permission) : bool
        {
           return $this->permissions[$permission] ?? false;
        }

- Trong *app/post.php* thêm như sau 

        protected $fillable = [
          'title', 'slug', 'body', 'user_id'
        ];

        public function owner()
        {
           return $this->belongsTo(User::class);
        }

        public function scopePublished($query)
        {
           return $query->where('published', true);
        }

        public function scopeUnpublished($query)
        {
           return $query->where('published', false);
        }

- tạo các file seeding để add dữ liệu 

  + php artisan make:seeder RolesSeeder

  + php artisan make:seeder UsersSeeder

  + php artisan make:seeder PostsSeeder

- Nhập dữ liệu cho các bảng trong csdl

# Tài liệu tham khảo

- [link](https://allaravel.com/laravel-tutorials/phan-quyen-nguoi-dung-voi-laravel-authorization/)