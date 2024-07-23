
在写Python项目的时候，需要自己手动管理数据库session， 但是在写java的时候，不需要手动管理，这个根ORM框架有关吗？
这个是需要解决的一个问题。

什么是UnitOfWork？也是需要去了解。

```python
# -*- coding: utf-8 -*-
from sqlalchemy import text
from sqlalchemy.ext.asyncio import AsyncSession
from sqlalchemy.engine.cursor import CursorResult
from sqlalchemy.engine.row import Row
from sqlalchemy.orm import Session
from tests.sync_.dbbase import get_asyncdb_session, get_db_session, remove_scoped_session
import asyncio


class UnitWork:
    async_session: AsyncSession = None
    session: Session = None

    def __enter__(self):
        self.session = get_db_session()
        self.session.begin()
        return self

    def __exit__(self, exc_type, exc_val, exc_tb):
        if not self.session:
            return
        try:
            self.session.commit()
        except Exception as ex:
            self.session.rollback()
            raise ex
        finally:
            self.session.close()
            remove_scoped_session()
            # self.session.remove()
        pass

    async def __aenter__(self):
        self.async_session = get_asyncdb_session()
        self.async_session.begin()
        return self

    async def __aexit__(self, exc_type, exc_val, exc_tb):
        try:
            await self.async_session.commit()
        except Exception as ex:
            await self.async_session.rollback()
            raise ex
        finally:
            await self.async_session.close()


if __name__ == '__main__':
    async def test():
        work: UnitWork
        async with UnitWork() as work:
            res: CursorResult = await work.async_session.execute(text('select * from pub."Test"'))
            cur: Row
            for cur in res:
                print((cur, type(cur)))

            print(type(res))
            print(res)


    loop = asyncio.get_event_loop()
    loop.run_until_complete(test())

    print(type(loop))

    with UnitWork() as work:
        print(type(work.session))
        result = work.session.execute('select * from pub."Test"')
        for row in result:
            print(row)
```