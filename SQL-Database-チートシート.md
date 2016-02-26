SQL Database v12 の基本機能

• SQL Database V12 の新機能

https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-v12-whats-new/

SQL Server 2016 Core
• 互換性レベル 130 (プレビュー)
	○ ALTER DATABASE Compatibility Level (Transact-SQL)
https://msdn.microsoft.com/en-us/library/bb510680.aspx
		§ INSERT SELECT による並列 INSERT
		§ In-Memory OLTP の並列プラン
		§ 新しい基数推定
		§ 列ストアインデックスのバッチモード対象の増加
	○ 現状デフォルトは 120 (SQL Server 2014)) 
• SQL Server 2016 の構文サポート
	○ New T-SQL programmability features in Azure SQL Database
https://azure.microsoft.com/ja-jp/updates/new-t-sql-programmability-features-in-azure-sql-database/

データ操作
• Azure SQL Database の Transact-SQL の相違点
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-transact-sql-information/
• オンラインインデックス操作
	○ CREATE INDEX (Transact-SQL)
https://msdn.microsoft.com/en-us/library/ms188783.aspx
	○ ALTER INDEX (Transact-SQL)
https://msdn.microsoft.com/en-us/library/ms188388.aspx
• パーティショニング
	○ CREATE PARTITION FUNCTION (Transact-SQL)
https://msdn.microsoft.com/en-us/library/ms187802.aspx
	○ CREATE PARTITION SCHEME (Transact-SQL)
https://msdn.microsoft.com/en-us/library/ms179854.aspx
• フルテキスト検索
	○ Full-Text Search is now available in Azure SQL Database (GA)
https://azure.microsoft.com/ja-jp/blog/full-text-search-is-now-available-for-preview-in-azure-sql-database/
• Elastic Database Query (プレビュー)
	○ Azure SQL Database エラスティック データベース クエリの概要 (プレビュー)
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-elastic-query-overview/

データリストア
• Point in time restore (PITR)
	○ Azure SQL Database Point in Time Restore
https://azure.microsoft.com/ja-jp/blog/azure-sql-database-point-in-time-restore/
• 削除されたデータベースのリストア
	○ ユーザー エラーからの Azure SQL Database の復旧
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-user-error-recovery/
• インポート/エクスポート(bacpac)
	○ Azure SQL Database の BACPAC の作成およびエクスポート
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-export/
	○ BACPAC ファイルをインポートして新しい Azure SQL Database を作成する
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-import/
• データベース コピー
	○ Azure SQL Database のコピー
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-copy/

データ同期
• レプリケーション (トランザクションレプリケーションのサブスクライバーとして動作)
	○ Replication to SQL Database
https://msdn.microsoft.com/en-us/library/mt589530.aspx
• 変更の追跡
	○ How to Sync SQL Server Data with Azure Search
https://azure.microsoft.com/ja-jp/blog/how-to-sync-sql-server-data-with-azure-search/

クエリ管理
• クエリストア
	○ Monitoring Performance By Using the Query Store
https://msdn.microsoft.com/en-us/library/dn817826.aspx
• インデックスアドバイザー
	○ SQL Database Index Advisor
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-index-advisor/
• 拡張イベント (プレビュー)
	○ SQL Database の拡張イベント
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-xevent-db-diff-from-svr/
• Query Performance Insight (プレビュー)
	○ Azure SQL Database Query Performance Insight
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-query-performance/

セキュリティ
• 行レベルセキュリティ  (RLS)
	○ ブロック述語をサポート
	○ Row-Level Security
https://msdn.microsoft.com/en-us/library/dn765131.aspx
• Azure AD 認証
	○ Azure Active Directory 認証を使用して SQL Database に接続する
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-aad-authentication/
• 暗号化
	○ 列レベル暗号化 (CLE)
		§ ENCRYPTBYCERT (Transact-SQL)
https://msdn.microsoft.com/en-us/ms188061
		§ ENCRYPTBYASYMKEY (Transact-SQL)
https://msdn.microsoft.com/en-us/ms186950
		§ ENCRYPTBYKEY (Transact-SQL)
https://msdn.microsoft.com/en-us/ms174361
		§ ENCRYPTBYPASSPHRASE (Transact-SQL)
https://msdn.microsoft.com/en-us/ms190357
	○ 透過的データ暗号化 (TDE)
		§ Azure SQL Database の Transparent Data Encryption
https://msdn.microsoft.com/ja-jp/library/dn948096.aspx
	○ Always Encrypted (プレビュー)
		§ Always Encrypted (Database Engine)
https://msdn.microsoft.com/en-us/library/mt163865.aspx
• 動的データマスク
	○ SQL Database 動的データ マスクの使用 (Azure ポータル)
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-dynamic-data-masking-get-started/
	○ Dynamic Data Masking
https://msdn.microsoft.com/en-us/library/mt130841.aspx
• 脅威検知 (プレビュー)
	○ SQL Database 脅威の検出の概要
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-threat-detection-get-started/
• データベース監査
	○ SQL Database 監査の使用
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-auditing-get-started/
• ファイアウォール
	○ サーバーレベル / データベースレベル
		§ Azure SQL データベース ファイアウォールを構成する方法
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-firewall-configure/
		§ 方法: TSQL を使用してファイアウォール設定を構成する (SQL Database)
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-configure-firewall-settings-tsql/
			□ 現状、データベースレベルのファイアウォールはポータルから設定できない
	○ 仮想マシンからのアクセス
		§ Ports beyond 1433 for ADO.NET 4.5, and SQL Database V12 (ADO.NET 4.5、SQL Database V12 における 1433 以外のポート)
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-develop-direct-route-ports-adonet-v12/
• 通信の暗号化
	○ Azure SQL Database のセキュリティのガイドラインと制限事項
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-security-guidelines/
• 参考
	○ Security Center for SQL Server Database Engine and Azure SQL Database
https://msdn.microsoft.com/en-us/bb510589.aspx


Standard 以上の機能
• Geo レプリケーション
	○ T-SQL によるフェールオーバーをサポート
Transact-SQL を使用して Azure SQL Database の geo レプリケーションを構成する
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-geo-replication-transact-sql/
	
Premium の機能
• Active Geo レプリケーション
	○ Azure SQL Database のアクティブ geo レプリケーション
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-geo-replication-overview/
• Operational Analytics
	○ SQL Database でのインメモリ (プレビュー) の使用
https://azure.microsoft.com/en-us/documentation/articles/sql-database-in-memory/
	• In-Memory OLTP (プレビュー)
	• 列ストアインデックス 
		○ クラスター化列ストアインデックス
		○ 非クラスター化列ストアインデックス
• 並列クエリ (P2 以上)
	• 
Elastic Database (プレビュー)
• リソースを共有するエラスティック データベース プールを使用して SQL データベースの爆発的な成長に対処する
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-elastic-pool/

Elastic Scale (プレビュー)
• Elastic Database ツールの概要
https://azure.microsoft.com/ja-jp/documentation/articles/sql-database-elastic-scale-get-started/

参考
• サービスの更新情報
https://azure.microsoft.com/ja-jp/updates/?service=sql-database