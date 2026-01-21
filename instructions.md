0. Краткая цель (1-строчно)

Построить production-ready веб-систему (FastAPI + PostgreSQL + React/TypeScript + Tailwind) для отслеживания жизненного цикла заказов и индивидуальных сборок аккумуляторов, где все изменения фиксируются как события; сканирующие приложения пишут в отдельные таблицы PostgreSQL, а backend конвертирует их в события и управляет логикой присвоения тестировщиков.

1. Что получить в результате (конкретно)

AI-агент (Copilot) должен создать проект с:

Backend: FastAPI проект с SQLAlchemy, Alembic миграциями, Pydantic схемами, REST API.

Worker/Listener: компонент, который принимает/обрабатывает новые строки в scan_events_* (рекомендуем — LISTEN/NOTIFY + триггер; fallback — polling).

Модели БД (см. раздел 3) + Alembic миграции.

Логика валидирования переходов этапов и управления тестировщиками с транзакционной строгой блокировкой.

Импортер тестовых отчетов из внешних SQLite файлов (загрузка файла через API и/или чтение из заранее заданной директории).

Frontend: React + TypeScript + Tailwind (страницы: Дашборд, Список сборок, Карточка сборки, Экран тестировщиков, Журнал событий, Импорт отчётов).

README с инструкциями по установке, миграциям, запуску и настройке сканирующих приложений.

Docker Compose для разработки (Postgres + backend + frontend).

2. Структура репозитория (предложение)
battery-tracker/
├─ backend/
│  ├─ app/
│  │  ├─ main.py
│  │  ├─ core/
│  │  │  ├─ config.py
│  │  │  └─ logger.py
│  │  ├─ models/
│  │  │  └─ __init__.py
│  │  ├─ db/
│  │  │  ├─ base.py
│  │  │  └─ session.py
│  │  ├─ api/
│  │  │  ├─ v1/
│  │  │  │  ├─ endpoints/
│  │  │  │  │  ├─ assemblies.py
│  │  │  │  │  ├─ scans.py
│  │  │  │  │  ├─ testers.py
│  │  │  │  │  └─ reports.py
│  │  │  │  └─ deps.py
│  │  ├─ services/
│  │  │  ├─ scan_processor.py
│  │  │  ├─ tester_management.py
│  │  │  └─ report_importer.py
│  │  ├─ schemas/
│  │  └─ alembic/ (symlink or separate alembic dir)
│  ├─ alembic.ini
│  └─ Dockerfile
├─ frontend/
│  ├─ src/
│  │  ├─ pages/
│  │  │  ├─ Dashboard.tsx
│  │  │  ├─ Assembly.tsx
│  │  │  ├─ Testers.tsx
│  │  │  └─ ImportReports.tsx
│  │  ├─ components/
│  │  └─ api/
│  └─ Dockerfile
├─ docker-compose.yml
├─ README.md
└─ .github/workflows/ci.yml


Copilot: создай этот каркас и затем заполни критические файлы, отмеченные ниже.

3. Модель данных — детально (SQLAlchemy + PostgreSQL)

Ниже — точные поля. Copilot должен сгенерировать SQLAlchemy declarative-модели и Alembic миграции.

3.1 orders
class Order(Base):
    __tablename__ = "orders"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    order_number = Column(String(64), unique=True, nullable=False)  # ИПНФ-000123
    customer_name = Column(String(255))
    total_assemblies = Column(Integer, nullable=False, default=0)
    created_at = Column(DateTime(timezone=True), server_default=func.now())

3.2 assemblies
class Assembly(Base):
    __tablename__ = "assemblies"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    assembly_serial = Column(String(128), unique=True, nullable=False)  # ИПНФ-20260121-0001
    order_id = Column(UUID(as_uuid=True), ForeignKey("orders.id"), nullable=False)
    current_stage_id = Column(Integer, ForeignKey("stages.id"), nullable=True)  # кеш
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    order = relationship("Order", back_populates="assemblies")

3.3 stages
class Stage(Base):
    __tablename__ = "stages"
    id = Column(Integer, primary_key=True)
    code = Column(String(64), unique=True, nullable=False)
    name = Column(String(255))
    sequence_order = Column(Integer, nullable=False)
    is_terminal = Column(Boolean, default=False)


Заполнить initial data (migration) со следующими этапами (пример):

COMPONENTS_QC (1)

ASSEMBLY (2)

LABELING (3)

TESTING (4)

HOUSING (5)

FINAL_QC (6)

WAREHOUSE (7)

3.4 stage_transitions
class StageTransition(Base):
    __tablename__ = "stage_transitions"
    id = Column(Integer, primary_key=True)
    from_stage_id = Column(Integer, ForeignKey("stages.id"), nullable=False)
    to_stage_id = Column(Integer, ForeignKey("stages.id"), nullable=False)
    is_exception = Column(Boolean, default=False)

3.5 events
class Event(Base):
    __tablename__ = "events"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    assembly_id = Column(UUID(as_uuid=True), ForeignKey("assemblies.id"), nullable=False)
    stage_id = Column(Integer, ForeignKey("stages.id"), nullable=True)
    event_type = Column(String(64), nullable=False)  # SCAN, TEST_ASSIGN, TEST_FINISHED, QC_PASS, etc
    result = Column(String(16), nullable=True)  # OK / FAIL / INFO
    timestamp = Column(DateTime(timezone=True), server_default=func.now())
    operator_name = Column(String(255), nullable=True)
    metadata = Column(JSONB, nullable=True)


Индекс: (assembly_id, timestamp)

3.6 testers
class Tester(Base):
    __tablename__ = "testers"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    tester_code = Column(String(128), unique=True, nullable=False)  # DataMatrix идентификатор
    location = Column(String(255), nullable=True)
    status = Column(String(32), nullable=False, default="AVAILABLE")  # AVAILABLE/BUSY/OUT_OF_ORDER

3.7 tester_assignments
class TesterAssignment(Base):
    __tablename__ = "tester_assignments"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    tester_id = Column(UUID(as_uuid=True), ForeignKey("testers.id"), nullable=False)
    assembly_id = Column(UUID(as_uuid=True), ForeignKey("assemblies.id"), nullable=False)
    start_time = Column(DateTime(timezone=True), server_default=func.now())
    end_time = Column(DateTime(timezone=True), nullable=True)


Constraint: only one active assignment per tester (enforce with partial unique index WHERE end_time IS NULL).

3.8 test_reports
class TestReport(Base):
    __tablename__ = "test_reports"
    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    assembly_serial = Column(String(128), nullable=False, index=True)
    tester_code = Column(String(128))
    test_start = Column(DateTime(timezone=True))
    test_end = Column(DateTime(timezone=True))
    duration = Column(Float)
    capacity = Column(Float)
    source = Column(String(255))
    created_at = Column(DateTime(timezone=True), server_default=func.now())

3.9 scan_events_* (raw tables where scanners write)
-- для каждого типа таблица одинаковой структуры, имя differs
CREATE TABLE scan_events_generic (
  id BIGSERIAL PRIMARY KEY,
  scanned_code TEXT NOT NULL,
  action TEXT NOT NULL,
  timestamp TIMESTAMP WITH TIME ZONE DEFAULT now(),
  raw_payload JSONB
);


Copilot: создать такую же таблицу scan_events_testing и scan_events_final_qc. Также добавить колонку processed boolean default false или processed_at TIMESTAMP чтобы отмечать, что backend уже обработал запись.

4. Миграции (Alembic)

Сгенерировать начальную миграцию, создающую все таблицы.

В миграции добавить заполнение stages и stage_transitions (INSERT).

Добавить индекс unique partial для tester_assignments UNIQUE (tester_id) WHERE end_time IS NULL.

Пример Alembic revision template (файл .py с upgrade/downgrade) — Copilot должен взять это как образец и сгенерировать корректный код.

5. Backend: основной API и логика
5.1 Конфигурация

Файл core/config.py: читать DATABASE_URL, REDIS_URL (если нужен), SCAN_POLL_INTERVAL.

Все секреты из .env.

5.2 Точки входа API (FastAPI)

Маршруты (v1):

POST /api/v1/scan
Тело:

{
  "scanned_code": "ИПНФ-20260121-0001",
  "action": "TEST_ASSIGN",
  "tester_code": "TESTER-03",
  "operator_name": "Иванов",
  "metadata": {...}
}


Поведение:

Валидирует, сопоставляет assembly по serial.

На основе action:

TEST_ASSIGN → попробовать назначить тестировщик (см. обработчик ниже).

TEST_FINISHED → закрыть assignment, создать TestReport (если передан), создать Event.

Другие действия → создать Event.

Возвращает 200 + event info или 4xx с объяснением.

GET /api/v1/assemblies — фильтры: stage, order_number, serial, paging.

GET /api/v1/assemblies/{assembly_serial} — детализация + события.

GET /api/v1/assemblies/{assembly_serial}/events

GET /api/v1/testers — текущий статус.

POST /api/v1/reports/upload — upload SQLite file endpoint.

POST /api/v1/reports/import-from-dir — trigger importer to scan a directory (для локальной интеграции).

5.3 Критическая логика: назначение тестировщика (concurrency!)

Алгоритм при TEST_ASSIGN:

В транзакции:

Найти Tester по tester_code (или по availability если tester_code не передан).

Убедиться, что у тестера нет active assignment (SELECT ... FOR UPDATE или partial unique index).

Создать TesterAssignment с start_time=now().

Создать Event (event_type=TEST_ASSIGNED).

Обновить Tester.status = BUSY.

Обновить Assembly.current_stage_id = testing_stage_id (caching).

Коммит.

Использовать явную транзакцию через SQLAlchemy async with session.begin() и SELECT ... FOR UPDATE при необходимости. Альтернатива: использовать Postgres advisory locks (если нужен надежный конкурентный контроль между процессов).

5.4 Обработка scan_events_* (raw → Event)

Рекомендуемые варианты (выбрать оба, с приоритетом LISTEN/NOTIFY):

A. LISTEN/NOTIFY approach (рекомендуем)

Для каждой INSERT в scan_events_* создать trigger, который вызывает NOTIFY 'scan_events' , json_build_object('table','scan_events_testing','id', NEW.id)::text.

В backend создать async task, который открывает psycopg connection и LISTEN scan_events. При получении payload — backend читает строку по id и вызывает процессор scan_processor.process_raw_scan_row(row).

B. Polling fallback

Worker опрашивает scan_events_* WHERE processed = false ORDER BY id LIMIT 100 каждые N секунд (настраиваемо). Обрабатывает batch, ставит processed = true с processed_at.

Processing steps

Найти assembly по scanned_code или если это tester_code — сопоставить.

Сформировать Event с event_type на основе поля action или derived action mapping.

Если action = TEST_ASSIGN, привести в исполнение алгоритм тест-назначения (см. 5.3).

Если action = TEST_FINISHED, закрыть assignment, создать TestReport запись (metadata может содержать capacity, start, end).

Отметить raw row as processed (processed_at).

5.5 Импорт Test Reports из SQLite

API:

POST /api/v1/reports/upload — multipart/form-data file upload. Backend сохраняет файл во временную папку, запускает importer.

POST /api/v1/reports/import-from-dir — path param.

Importer:

Открыть sqlite file (sqlite3).

Предположить минимальную схему: таблица reports с колонками assembly_serial, tester_code, start, end, capacity. Но сделать импортер конфигурируемым: если нет столбцов, использовать mapping settings (yaml/json).

Для каждой row:

Корректно парсить timestamps (UTC).

Записывать в test_reports.

Создавать Event TEST_FINISHED для соответствующей assembly если ещё не создан.

Mark file as processed (move to /data/processed/).

6. Frontend (React + TypeScript + Tailwind)
6.1 Структура фронтенда
frontend/src/
├─ pages/
│  ├─ Dashboard.tsx
│  ├─ AssembliesList.tsx
│  ├─ AssemblyPage.tsx
│  ├─ TestersBoard.tsx
│  └─ ImportReports.tsx
├─ components/
│  ├─ AssemblyRow.tsx
│  ├─ EventTimeline.tsx
│  ├─ TesterCard.tsx
│  └─ Filters.tsx
├─ api/
│  └─ api.ts  (axios wrapper)
└─ hooks/
   └─ useAssemblies.ts

6.2 UI guidelines

Промышленный стиль: карта/таблица с чёткой типографикой, контрастные кнопки, минимальная анимация.

Использовать shadcn/ui для карточек и модалок.

Цветовая палитра: нейтральные серые + зеленый(OK)/красный(FAIL)/желтый(IN PROGRESS).

В таблицах: колонны Serial, Order, Current Stage, Since, Tester, Actions.

6.3 Ключевые компоненты

Dashboard — сводка: количество сборок в каждом этапе, список bottlenecks (самые долгоиграющие), quick-filters.

AssemblyPage — карточка сборки: верхняя строка с основными полями, под ней EventTimeline (vertical list), справа — TestReports (файлы/ссылки).

TestersBoard — grid of TesterCard (код, статус, current assembly, start_time, кнопки Release/Mark OutOfOrder).

6.4 Примеры API вызовов (axios)
// api.ts
export const getAssemblies = (params) => axios.get('/api/v1/assemblies', { params });
export const postScan = (payload) => axios.post('/api/v1/scan', payload);
export const uploadReport = (formData) => axios.post('/api/v1/reports/upload', formData);


Include optimistic updates for assigning testers.

7. Docker / Dev environment

docker-compose.yml should define services:

db: postgres:15

backend: build ./backend

frontend: build ./frontend

optionally: pgadmin

Environment variables: DATABASE_URL=postgresql+asyncpg://postgres:password@db:5432/batterydb

Provide Makefile or npm scripts.

8. Безопасность / Аутентификация (минимально)

По умолчанию — оставить базовую заглушку для auth (FastAPI dependency get_current_user) — возвращает operator_name из header X-Operator-Name. Пометить TODO на будущее: заменить на OAuth2 / JWT.

Логи audit: логировать все входящие scan-запросы и raw events.

9. Транзакционность и параллелизм — детально (для Copilot)

Назначение тестировщика (пример реализации)

Pseudocode (SQLAlchemy async):

async def assign_tester(session: AsyncSession, assembly: Assembly, tester_code: str, operator_name: str):
    async with session.begin():
        # Option 1: lock tester row
        tester = await session.execute(select(Tester).where(Tester.tester_code==tester_code).with_for_update())
        tester = tester.scalar_one_or_none()
        if not tester:
            raise HTTPException(404, "tester not found")
        # check active assignment
        active = await session.execute(
            select(TesterAssignment).where(TesterAssignment.tester_id==tester.id, TesterAssignment.end_time==None).with_for_update()
        )
        if active.first():
            raise HTTPException(409, "tester busy")
        # create assignment
        assignment = TesterAssignment(tester_id=tester.id, assembly_id=assembly.id)
        session.add(assignment)
        tester.status = "BUSY"
        # create event
        evt = Event(assembly_id=assembly.id, event_type="TEST_ASSIGNED", stage_id=testing_stage.id, metadata={"tester_code": tester_code}, operator_name=operator_name)
        session.add(evt)


Альтернатива (advisory locks):

Перед созданием assignment выполнить SELECT pg_try_advisory_xact_lock(hashtext(tester_code)). Если false → busy.

Добавить retries/backoff в случае race.

10. Обработка ошибок и логирование

Все API ошибки возвращать как JSON { "detail": "message" }.

Логи: uvicorn + structlog (или std logging), rotate logs.

При ошибках импорта — генерация отчёта / запись в таблицу import_errors.

11. README — содержание

README должен включать:

Описание проекта.

Требования (Python 3.11, Node 18+, Docker).

Переменные окружения (примеры).

Команды:

docker compose up --build

cd backend && alembic upgrade head

uvicorn app.main:app --reload

cd frontend && npm install && npm run dev

Как настроить сканирующие приложения:

Для прямого POST: отправлять на /api/v1/scan

Для записи в DB: писать в scan_events_testing/scan_events_final_qc/scan_events_generic и backend будет слушать (описать trigger и NOTIFY SQL)

Пример payload для /api/v1/scan (см. 5.2).

Инструкция по тестированию импорта SQLite (пример curl multi-part).

12. Тесты (минимальные требования)

Unit tests для:

assignment logic (concurrency simulation)

importer parsing

API endpoint /api/v1/scan behavior

Use pytest + httpx AsyncClient for integration tests.

13. CI (GitHub Actions skeleton)

ci.yml:

Steps: checkout, setup Python, install deps, run alembic (dry-run), run pytest, build frontend (typecheck).

14. Дополнительные мелочи (чтобы агент не забыл)

Все timestamps в UTC, хранить timezone-aware (Postgres TIMESTAMP WITH TIME ZONE).

assembly_serial format: prefixed with order number + date + sequence; валидацию: regexp ^[A-ZА-ЯЁ0-9\-]+$.

Make sure to add unique constraints and indices for performance:

assemblies.assembly_serial (unique)

events (index on assembly_id + timestamp)

test_reports.assembly_serial

Use JSONB for flexible metadata (Postgres).

Подумать о retention policy для raw scan tables — старые записи архивировать (policy in README).

15. Примеры удобных SQL триггеров (NOTIFY)

Copilot: сгенерировать SQL для trigger function:

CREATE FUNCTION notify_scan_event() RETURNS trigger AS $$
DECLARE
  payload JSON;
BEGIN
  payload = json_build_object('table', TG_TABLE_NAME, 'id', NEW.id);
  PERFORM pg_notify('scan_events', payload::text);
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_notify_scan_events
AFTER INSERT ON scan_events_testing
FOR EACH ROW EXECUTE FUNCTION notify_scan_event();


Backend: подписаться на канал scan_events и при получении json payload читать указанную таблицу/id.

16. Примеры запросов (curl)

Assign test by API:

curl -X POST "http://localhost:8000/api/v1/scan" \
  -H "Content-Type: application/json" \
  -d '{
    "scanned_code": "ИПНФ-20260121-0001",
    "action": "TEST_ASSIGN",
    "tester_code": "TESTER-03",
    "operator_name": "Иванов"
  }'


Upload sqlite report:

curl -X POST "http://localhost:8000/api/v1/reports/upload" \
  -F "file=@/path/to/report.sqlite"

17. Комментарии / TODO для Copilot (в коде)

В коде добавить явные # TODO или /* TODO */ комментарии в точках, где требуется ручная настройка:

Auth implementation (stub).

Mapping rules for non-standard sqlite schemas.

Business rules for exceptional stage transitions (если нужно специфическое поведение).

18. План по итерациям (что Copilot должен внедрить по шагам)

Создать каркас проекта (backend + frontend + docker-compose).

Сгенерировать SQLAlchemy модели и Alembic миграцию (initial).

Реализовать базовый API (assemblies list, detail, events).

Реализовать scan endpoint (/api/v1/scan) с базовой логикой (create Event).

Реализовать LISTEN/NOTIFY listener + trigger SQL + raw table processor.

Реализовать tester assignment logic с транзакциями и тестами.

Реализовать importer sqlite + upload endpoint.

Сделать frontend (Dashboard + Assembly Page + TestersBoard + Upload page).

Добавить pytest tests и CI skeleton.

Документировать README.

Copilot: делай коммиты по каждому пункту и оставляй краткие сообщения коммитов.

19. Final note — стиль и уровень детализации

Код должен быть читабельным, модульным и документированным.

Пиши типизированный TypeScript во frontend.

Для backend предпочитай async SQLAlchemy + asyncpg + FastAPI.

Не "жалей" комментариев в сложных местах (транзакции, locks, listener).

Указывай примеры payload и примеры ответов в каждом endpoint handler docstring.