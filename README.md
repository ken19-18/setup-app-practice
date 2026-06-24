# setup-app-practice

## 概要

COACHTECH 教材 Tutorial 9-1 「環境構築ハンズオン」で作成した成果物です。Laravel Sail とDocker を使って、Tutorial 9~10のハンズオンで使う開発環境を構築しました。

## 使用技技術

- PHP 8.x
- Laravel 10.x
- Laravel Sail (Docker Compose)
- MySQL, phpMyAdmin

## 学んだこと

- Laravel Sailを使うことでDocker環境を簡単に構築出ることを学びました。
- Dockerの構造でポート番号の役割。
- php artisan key:generate でアプリケーションキーを生成する役割となぜ　必要か。
- だからアプリの設定が入っている.envをgithubに上げないということ。

## 動作確認

- ターミナルで sail up -d でコンテナ起動
- http://localhostでLaeavelの画面確認
- http://localhost:8080でphpMyAdminを確認
