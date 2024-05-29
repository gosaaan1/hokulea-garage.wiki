## 宣言型マッピング と 命令型マッピング

<!-- [モデルの宣言](https://docs.sqlalchemy.org/en/20/orm/quickstart.html#declare-modelsa) -->

- [宣言型マッピング](https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html#declarative-mapping)： SQLAlchemyで主に使用する書き方。

```
from sqlalchemy import Integer, String, ForeignKey
from sqlalchemy.orm import DeclarativeBase
from sqlalchemy.orm import Mapped
from sqlalchemy.orm import mapped_column


# declarative base class
class Base(DeclarativeBase):
    pass


# an example mapping using the base
class User(Base):
    __tablename__ = "user"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str]
    fullname: Mapped[str] = mapped_column(String(30))
    nickname: Mapped[Optional[str]]
```

- [命令型マッピング](https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html#imperative-mapping)： 古典的（クラシック）な書き方。宣言型マッピングを使いましょう。

```
from sqlalchemy import Table, Column, Integer, String, ForeignKey
from sqlalchemy.orm import registry

mapper_registry = registry()

user_table = Table(
    "user",
    mapper_registry.metadata,
    Column("id", Integer, primary_key=True),
    Column("name", String(50)),
    Column("fullname", String(50)),
    Column("nickname", String(12)),
)


class User:
    pass


mapper_registry.map_imperatively(User, user_table)
```

## [SQLAlchemy統合チュートリアル](https://docs.sqlalchemy.org/en/20/tutorial/index.html#unified-tutorial)

<!--
### [Establishing Connectivity - the Engine](https://docs.sqlalchemy.org/en/20/tutorial/engine.html)： コネクティビティの確立
### [Working with Transactions and the DBAPI](https://docs.sqlalchemy.org/en/20/tutorial/dbapi_transactions.html)： トランザクションとDBAPIの操作
-->

### [ORM Query Guide](https://docs.sqlalchemy.org/en/20/orm/queryguide/index.html#orm-querying-guide)

- ユースケース別なので、こちらの方がわかりやすい？

### [Working with Database Metadata](https://docs.sqlalchemy.org/en/20/tutorial/metadata.html)： データベース・メタデータの操作

- SQLAlchemy式言語を使い始めるには、データベース全体を表す[オブジェクトを構築する](https://docs.sqlalchemy.org/en/20/tutorial/metadata.html#tutorial-orm-table-metadata)必要があります。

### [Data Manipulation with the ORM](https://docs.sqlalchemy.org/en/20/tutorial/orm_data_manipulation.html)： ORM によるデータ操作

- INSERT, SELECT, UPDATE, DELETE の基本。

### [Working with ORM Related Objects](https://docs.sqlalchemy.org/en/20/tutorial/orm_related_objects.html)： ORM 関連オブジェクトの操作

- リレーションとテーブル結合について。

### [Further Reading](https://docs.sqlalchemy.org/en/20/tutorial/further_reading.html)： 参考文献

以下のセクションは、概念について説明する主要なトップレベルのセクションです。
このチュートリアルでは、各サブシステムのさらに多くの機能について詳しく説明します。

#### Core Essential Reference

- [Working with Engines and Connections](https://docs.sqlalchemy.org/en/20/core/connections.html)
- [Schema Definition Language](https://docs.sqlalchemy.org/en/20/core/schema.html)
- [SQL Statements and Expressions API](https://docs.sqlalchemy.org/en/20/core/expression_api.html)
- [SQL Datatype Objects](https://docs.sqlalchemy.org/en/20/core/types.html)

#### ORM Essential Reference

- [ORM Mapped Class Configuration](https://docs.sqlalchemy.org/en/20/orm/mapper_config.html)
- [Relationship Configuration](https://docs.sqlalchemy.org/en/20/orm/relationships.html)
- [Using the Session](https://docs.sqlalchemy.org/en/20/orm/session.html)
- [ORM Querying Guide](https://docs.sqlalchemy.org/en/20/orm/queryguide/index.html)

## 生産性を高めるために

<!-- [宣言型によるテーブル構成](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html) -->

### Python型へのマッピング

- [複数の型構成を Python 型にマッピングする](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#mapping-multiple-type-configurations-to-python-types)： 文字列の長さや数値の精度に名前を付けて管理することができる。
- [列全体の宣言を Python 型にマッピングする](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#mapping-whole-column-declarations-to-python-types)： 列の属性（NOT NULL制約付きの日時など、列全体の宣言の組み合わせに名前を付けて管理することができる。
- [タイプマップで Python または pep-586 型を使用する](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#using-python-enum-or-pep-586-literal-types-in-the-type-map)： 独自の列挙型を管理することができる。

<!-- - [テーブルとメタデータへのアクセス](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#accessing-table-and-metadata) -->
<!-- - [宣言型テーブルの構成](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#declarative-table-configuration) -->

- [宣言型テーブルを使用した明示的なスキーマ名](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#explicit-schema-name-with-declarative-table)： モデルを管理するスキーマを指定することができる。

```
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass


class MyClass(Base):
    __tablename__ = "sometable"
    __table_args__ = {"schema": "some_schema"}
```




