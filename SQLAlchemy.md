## [モデルの宣言](https://docs.sqlalchemy.org/en/20/orm/quickstart.html#declare-modelsa)

- [宣言型マッピング](https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html#declarative-mapping)： SQLAlchemyで主に使用する手法。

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

- [命令型マッピング](https://docs.sqlalchemy.org/en/20/orm/mapping_styles.html#imperative-mapping)： 古典的な書き方。宣言型マッピングを使いましょう。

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

## [宣言型によるテーブル構成](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html)

### Python型へのマッピング

- [複数の型構成を Python 型にマッピングする](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#mapping-multiple-type-configurations-to-python-types)： 文字列の長さや数値の精度に名前を付けて管理することができる。
- [列全体の宣言を Python 型にマッピングする](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#mapping-whole-column-declarations-to-python-types)： 列の属性（NOT NULL制約付きの日時など、列全体の宣言の組み合わせに名前を付けて管理することができる。
- [タイプマップで Python または pep-586 型を使用する](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#using-python-enum-or-pep-586-literal-types-in-the-type-map)： 独自の列挙型を管理することができる。

### データクラスの機能

### [テーブルとメタデータへのアクセス](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#accessing-table-and-metadata)

```
# access the Table
user_table = User.__table__
```

### [宣言型テーブルの構成](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#declarative-table-configuration)

```
class MyClass(Base):
    __tablename__ = "sometable"
    __table_args__ = {"mysql_engine": "InnoDB"}
```

### [宣言型テーブルを使用した明示的なスキーマ名](https://docs.sqlalchemy.org/en/20/orm/declarative_tables.html#explicit-schema-name-with-declarative-table)

```
from sqlalchemy.orm import DeclarativeBase


class Base(DeclarativeBase):
    pass


class MyClass(Base):
    __tablename__ = "sometable"
    __table_args__ = {"schema": "some_schema"}
```
