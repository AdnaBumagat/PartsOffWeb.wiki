php artisan tinker

$model = new User();

> $model->name = 'Admin';

> $model->email = 'Admin@example.com';

> $model->password = Hash::make('admin');

> $model->role = 2;

> $model->save();

> $model = new User();

> $model->name = 'Adrian';

> $model->email = 'Adrian@example.com';

> $model->password = Hash::make('admin');

> $model->role = 1;

> $model->save();