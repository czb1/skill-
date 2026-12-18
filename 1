"""Skill 评测：按范围内的 Skill 聚合各维度最新结果。

触发评测仍调用外部服务；结果查询直读 co_mlops 的任务/结果表，不再逐任务请求外部报告。
"""
import copy
import json
import math
import re
import threading
import time
from abc import ABC, abstractmethod
from collections import OrderedDict
from concurrent.futures import Future, ThreadPoolExecutor, TimeoutError as FutureTimeoutError, wait
from dataclasses import dataclass
from datetime import datetime, timezone
from functools import partial
from typing import Any, NamedTuple, Optional, Tuple
from uuid import uuid4

try:
    from typing import Protocol
except ImportError:
    from typing_extensions import Protocol

import requests
import urllib3

from common.config import constants, settings
from common.config.settings import MISSING_TIMESTAMP, RESULT_MODES, TERMINAL_STATES
from common.db.operators.coreinsight_operator import CoreinsightOperator, SkillEvalResultOperator
from common.logger import logger as runtime_logger
from common.utils import config_center_utils, decrypt


class SkillCatalog(Protocol):
    def query_scope_offering_ids(self, offering_id=None, pdu=None, department=None):
        ...

    def query_product_by_offering_id(self, offering_id):
        ...

    def query_evaluable_skills(self, offering_ids, keyword=None, page=1, page_size=10):
        ...

    def query_skill_eval_result_skills(self, offering_ids, keyword=None, page=1, page_size=10,
                                       skill_ids=None):
        ...

    def query_skill_eval_name_owners(self, skill_names):
        ...

    def query_skill_infos_by_ids(self, skill_ids):
        ...

    def query_skill_scope_products(self, skill_ids, offering_ids):
        ...

    def update_skill_package_info(self, skill_id, skill_package_url, version):
        ...


class PackageResolver(Protocol):
    def resolve(self, skill_info: dict, offering_ids: list) -> Tuple[str, str]:
        ...


class HarnessGateway(Protocol):
    def fetch_skills(self, first_scene, second_scene, dim_type, dim_name):
        ...

    def fetch_scenes(self, dim_code):
        ...


class EvaluationGateway(Protocol):
    def trigger(self, mode, skill, creator, model=None, agent=None, description=None):
        ...

    def fetch_latest_tasks_by_mode(self, skill_names) -> dict:
        ...

    def fetch_report(self, mode, external_task_id, updated_at=None):
        ...


class HttpTransport(Protocol):
    def get(self, url: str, **kwargs) -> Any:
        ...

    def post(self, url: str, **kwargs) -> Any:
        ...


class EvaluationModeStrategy(ABC):
    """新增模式实现此契约并注册，应用服务无需增加分支。"""

    @property
    @abstractmethod
    def key(self):
        ...

    @property
    @abstractmethod
    def name(self):
        ...

    @property
    @abstractmethod
    def submit_path(self):
        ...

    @abstractmethod
    def fields(self, common, model=None, agent=None, description=None):
        ...

    @abstractmethod
    def report_path(self, task_id):
        ...

    @abstractmethod
    def extract_report(self, data):
        ...


class StaticEvaluationStrategy(EvaluationModeStrategy):
    key = "STATIC"
    name = "静态评测"
    submit_path = "/api/v1/guard/tasks/static-eval"

    def fields(self, common, model=None, agent=None, description=None):
        fields = dict(common)
        if model:
            fields["model_name"] = model
        return fields

    def report_path(self, task_id):
        return f"/api/v1/guard/tasks/{task_id}/static-eval/report"

    def extract_report(self, data):
        return data.get("report")


class DynamicEvaluationStrategy(EvaluationModeStrategy):
    """触发、质量评测共享契约，差异由注册参数表达。"""

    def __init__(self, key, name, submit_path):
        self._key = key
        self._name = name
        self._submit_path = submit_path

    @property
    def key(self):
        return self._key

    @property
    def name(self):
        return self._name

    @property
    def submit_path(self):
        return self._submit_path

    def fields(self, common, model=None, agent=None, description=None):
        fields = dict(common)
        if agent:
            fields["agent"] = agent
        if model:
            fields["model"] = model
        if description:
            fields["description"] = description
        return fields

    def report_path(self, task_id):
        return f"/api/v1/tasks/{task_id}/report?mode={self.key}"

    def extract_report(self, data):
        return data


class ModeRegistry:
    def __init__(self, strategies, allowed_modes):
        self._strategies = {strategy.key: strategy for strategy in strategies}
        self._allowed_modes = tuple(mode for mode in allowed_modes if mode in self._strategies)

    def get(self, mode):
        try:
            return self._strategies[mode]
        except KeyError:
            raise ValueError(f"不支持的评测模式: {mode}") from None

    def validate(self, modes):
        if not modes:
            raise ValueError("modes 不能为空")
        result = []
        for mode in modes:
            mode = str(mode).upper()
            if mode not in self._allowed_modes:
                raise ValueError(
                    f"非法评测模式: {mode}（允许: {list(self._allowed_modes)}）")
            if mode not in result:
                result.append(mode)
        return result

    def describe(self):
        return {"modes": [{"key": strategy.key, "name": strategy.name}
                          for strategy in self._strategies.values()
                          if strategy.key in self._allowed_modes]}


def default_mode_registry(allowed_modes):
    return ModeRegistry((
        StaticEvaluationStrategy(),
        DynamicEvaluationStrategy("TRIGGER", "触发评测", "/api/v1/e2e-eval/trigger"),
        DynamicEvaluationStrategy("QUALITY", "质量评测", "/api/v1/e2e-eval/quality"),
    ), allowed_modes)


# ── 状态映射规则 ──

class TaskStatePolicy:
    def __init__(self, state_map):
        self.state_map = dict(state_map)

    def normalize(self, raw_state) -> str:
        """外部状态统一转小写本地状态。"""
        if not raw_state:
            return "queuing"
        return self.state_map.get(str(raw_state).upper(), str(raw_state).lower())

    def resolve(self, detail: dict, mode: str) -> str:
        """解析任务状态：优先取该评测模式的状态，缺失时回退到任务顶层状态。

        外部服务在静态评测失败时顶层 current_state 仍停留在 EXECUTING，
        只有 mode_states[<mode>].state 会变成 FAILED；只看顶层状态会导致
        任务永久停在 running。
        """
        mode_states = detail.get("mode_states") or {}
        mode_state = (mode_states.get(mode) or {}).get("state")
        return self.normalize(mode_state or detail.get("current_state"))


class ServerUrlProvider:
    """进程内惰性缓存；保留配置中心优先、默认地址兜底的行为。"""

    def __init__(self, config_reader, default_url, logger):
        self.config_reader = config_reader
        self.default_url = default_url
        self.logger = logger
        self._cached_url = None

    def __call__(self):
        if self._cached_url:
            return self._cached_url
        url = None
        try:
            url = self.config_reader("coreinsight.skill.eval.url")
        except Exception as e:
            self.logger.warning(f"读取 Skill 评测服务地址配置失败，使用默认地址: {e}")
        self._cached_url = (url or self.default_url()).rstrip("/")
        return self._cached_url


class ExpiringReadCache:
    """有限大小的进程内只读缓存；同键并发合并，失效后不回填旧请求。"""

    def __init__(self, max_entries=256, max_bytes=32 * 1024 * 1024, clock=time.monotonic,
                 copy_value=copy.deepcopy):
        self.max_entries = max(1, int(max_entries))
        self.max_bytes = max(1, int(max_bytes))
        self.clock = clock
        self._copy_value = copy_value
        self._lock = threading.Lock()
        self._entries = OrderedDict()
        self._inflight = {}
        self._generation = 0
        self._bytes = 0

    def clear(self):
        with self._lock:
            self._generation += 1
            self._entries.clear()
            self._bytes = 0
            for event in self._inflight.values():
                event.set()
            self._inflight.clear()

    def get_cached(self, key):
        with self._lock:
            entry = self._entries.get(key)
            if not entry or entry[0] <= self.clock() or entry[2] is not None:
                return None
            self._entries.move_to_end(key)
        return self._returned_value(entry[1])

    def get(self, key, loader, ttl, empty_ttl=None, error_ttl=0):
        ttl = max(float(ttl), 0)
        empty_ttl = ttl if empty_ttl is None else max(float(empty_ttl), 0)
        error_ttl = max(float(error_ttl), 0)
        cached, load_key, event = self._lookup_or_reserve(key)
        if cached is None:
            return self._load_and_cache(load_key, event, loader, ttl, empty_ttl, error_ttl)
        if cached[2] is not None:
            raise cached[2]
        return self._returned_value(cached[1])

    def _lookup_or_reserve(self, key):
        """读取有效缓存项，或登记为该键在当前代次的加载线程。"""
        while True:
            with self._lock:
                cached = self._entries.get(key)
                if cached and cached[0] > self.clock():
                    self._entries.move_to_end(key)
                    load_key, event = None, None
                    break
                if cached:
                    self._bytes -= self._entries.pop(key)[3]
                    cached = None
                load_key = (self._generation, key)
                event = self._inflight.get(load_key)
                if event is None:
                    event = threading.Event()
                    self._inflight[load_key] = event
                    break
            event.wait()
        return cached, load_key, event

    def _load_and_cache(self, load_key, event, loader, ttl, empty_ttl, error_ttl):
        entry = None
        try:
            value = loader()
            duration = empty_ttl if value is None or value == [] else ttl
            if duration:
                weight = len(json.dumps(value, ensure_ascii=False, default=str).encode("utf-8"))
                if weight <= self.max_bytes:
                    entry = (self.clock() + duration, value, None, weight)
        except Exception as error:
            if error_ttl:
                entry = (self.clock() + error_ttl, None, error, 0)
            raise
        finally:
            self._finish_load(load_key, event, entry)
        return self._returned_value(value)

    def _finish_load(self, load_key, event, entry):
        generation, key = load_key
        with self._lock:
            if generation == self._generation and entry is not None:
                self._entries[key] = entry
                self._bytes += entry[3]
                while len(self._entries) > self.max_entries or self._bytes > self.max_bytes:
                    self._bytes -= self._entries.popitem(last=False)[1][3]
            self._inflight.pop(load_key, None)
            event.set()

    def _returned_value(self, value):
        return value if self._copy_value is None else self._copy_value(value)


class ThreadLocalHttpTransport:
    """每个工作线程复用连接；requests.Session 不在线程之间共享。"""

    def __init__(self, session_factory):
        self.session_factory = session_factory
        self._local = threading.local()

    def get(self, url, **kwargs):
        return self._session().get(url, **kwargs)

    def post(self, url, **kwargs):
        return self._session().post(url, **kwargs)

    def _session(self):
        if not hasattr(self._local, "session"):
            self._local.session = self.session_factory()
        return self._local.session


class SkillEvaluationTaskUnavailable(RuntimeError):
    """任务数据源暂时无法提供结果。"""


class TaskReader:
    """合并同一批查询，限制慢数据源占用的线程和请求等待时间。"""

    def __init__(self, load, source, timeout, max_workers, retry_delay=0):
        self.load = load
        self.source = source
        self.timeout = timeout
        self.max_workers = max_workers
        self.retry_delay = retry_delay
        self.retry_at = 0
        self.executor = ThreadPoolExecutor(max_workers=max_workers)
        self.lock = threading.Lock()
        self.active = {}

    def read(self, names):
        key = frozenset(names)
        if not key:
            return {}
        with self.lock:
            if time.monotonic() < self.retry_at:
                raise SkillEvaluationTaskUnavailable(f"{self.source}任务查询暂缓重试")
            self.active = {key: entry for key, entry in self.active.items() if not entry[0].done()}
            entry = self.active.get(key)
            if entry is None:
                if len(self.active) >= self.max_workers:
                    raise SkillEvaluationTaskUnavailable(f"{self.source}已有任务查询执行中")
                deadline = time.monotonic() + self.timeout
                future = self.executor.submit(self.load, key)
                entry = self.active[key] = (future, deadline)
        future, deadline = entry
        try:
            return future.result(timeout=max(0, deadline - time.monotonic()))
        except FutureTimeoutError as error:
            self._defer_retry()
            raise SkillEvaluationTaskUnavailable(f"{self.source}任务查询超过 {self.timeout:g} 秒") from error
        except Exception as error:
            self._defer_retry()
            raise SkillEvaluationTaskUnavailable(f"{self.source}任务查询失败: {type(error).__name__}") from error

    def _defer_retry(self):
        if self.retry_delay:
            with self.lock:
                self.retry_at = time.monotonic() + self.retry_delay


class SkillEvaluationHttpClient:
    _MAX_FILTERED_SKILL_NAMES = 4

    def __init__(self, http: HttpTransport, server_url, modes: ModeRegistry,
                 timeout, logger, task_cache_ttl=10, report_cache_ttl=300,
                 empty_report_ttl=3, page_workers=4, report_concurrency=8,
                 report_cache_max_entries=2048, report_cache_max_bytes=64 * 1024 * 1024):
        self.http = http
        self.server_url = server_url
        self.modes = modes
        self.timeout = timeout
        self.logger = logger
        self.task_cache_ttl = task_cache_ttl
        self.report_cache_ttl = report_cache_ttl
        self.empty_report_ttl = empty_report_ttl
        self.page_workers = max(1, int(page_workers))
        # 任务列表和索引共享容量限制，返回给调用方时才复制需要的任务。
        self._task_cache = ExpiringReadCache(max_entries=32, copy_value=None)
        self._page_executor = ThreadPoolExecutor(max_workers=self.page_workers)
        self._name_executor = ThreadPoolExecutor(max_workers=self._MAX_FILTERED_SKILL_NAMES)
        self.report_cache = ExpiringReadCache(max_entries=report_cache_max_entries,
                                              max_bytes=report_cache_max_bytes)
        self._report_slots = threading.BoundedSemaphore(max(1, int(report_concurrency)))

    def trigger(self, mode, skill, creator, model=None, agent=None, description=None):
        base = self.server_url()
        package_url = skill.get("skill_package_url")
        version = skill.get("version")
        if not package_url or not version:
            raise ValueError("Skill 缺少包地址或版本号，无法评测")
        strategy = self.modes.get(mode)
        fields = strategy.fields({
            "skill_package_url": package_url,
            "version": version,
            "creator": creator,
        }, model=model, agent=agent, description=description)
        files = {key: (None, str(value)) for key, value in fields.items()}
        url = base + strategy.submit_path
        self.logger.info(f"触发 Skill 评测: mode={mode}, skill_id={skill.get('skill_id')}, "
                         f"version={version}, url={url}")
        try:
            resp = self.http.post(url, files=files, verify=False, timeout=self.timeout())
        finally:
            # 超时也可能已创建任务；随后查询应绕过本进程的旧任务快照。
            self._task_cache.clear()
        self.logger.info(f"Skill 评测服务响应: mode={mode}, skill_id={skill.get('skill_id')}, "
                         f"status_code={resp.status_code}")
        resp.raise_for_status()
        result = resp.json() if resp.text else {}
        return result

    def fetch_all_tasks(self, page_size=100, skill_name=None, eval_mode=None):
        """始终查询 all 来源；名称/模式可缩小范围，名称仍须由业务层精确校验。

        不按全局 state 或 creator 过滤，避免丢失某一模式的最新任务。
        """
        page_size = min(max(int(page_size), 1), 100)
        filters = {"skill_name": skill_name, "eval_mode": eval_mode}
        key = ("pages", self.server_url(), page_size, skill_name, eval_mode)
        tasks = self._task_cache.get(key, lambda: self._collect_tasks(page_size, filters),
                                     ttl=self.task_cache_ttl, error_ttl=1)
        return copy.deepcopy(tasks)

    def fetch_report(self, mode, external_task_id, updated_at=None, timeout=None):
        key = (self.server_url(), mode, external_task_id, str(updated_at or ""))

        def fetch():
            strategy = self.modes.get(mode)
            with self._report_slots:
                resp = self.http.get(self.server_url() + strategy.report_path(external_task_id),
                                     verify=False, timeout=self.timeout() if timeout is None else timeout)
            if resp.status_code == 404:
                return None
            resp.raise_for_status()
            data = resp.json() if resp.text else {}
            if not isinstance(data, dict):
                raise RuntimeError("评测报告格式错误")
            report = strategy.extract_report(data)
            return report if report else None

        return self.report_cache.get(key, fetch, ttl=self.report_cache_ttl,
                                     empty_ttl=self.empty_report_ttl, error_ttl=2)

    def fetch_latest_tasks(self, skill_names):
        """兼容按任务返回的调用方，同一个任务可能对应多个模式。"""
        latest = self.fetch_latest_tasks_by_mode(skill_names)
        return list({str(task["task_id"]): task for task in latest.values()}.values())

    def fetch_latest_tasks_by_mode(self, skill_names, deadline=None) -> dict:
        """复用全量索引，冷缓存下只为少量指定名称并行查询外部任务。"""
        names = set(skill_names)
        if not names:
            return {}
        if deadline is None and len(names) > self._MAX_FILTERED_SKILL_NAMES:
            indexes = [self._task_index(None)]
        else:
            global_index = self._task_cache.get_cached(("latest", self.server_url(), None))
            if global_index is not None:
                indexes = [global_index]
            elif len(names) == 1:
                indexes = [self._task_index(next(iter(names)), deadline=deadline)]
            else:
                # 名称查询可能继续分页，分页使用独立线程池。
                indexes = self._name_executor.map(partial(self._task_index, deadline=deadline), names)
        tasks = {}
        for index in indexes:
            tasks.update(_indexed_tasks_for_names(index, names))
        return copy.deepcopy(tasks)

    def fetch_fallback_tasks_by_mode(self, skill_names):
        """回退时按当前页 Skill 名查询，限制分页读取耗时。"""
        return self.fetch_latest_tasks_by_mode(skill_names, deadline=time.monotonic() + 5)

    def _fetch_task_page(self, page, page_size, filters, deadline=None):
        params = {"page": page, "page_size": page_size, "platform_type": "all"}
        params.update({key: value for key, value in filters.items() if value is not None})
        timeout = self.timeout()
        if deadline is not None:
            remaining = deadline - time.monotonic()
            if remaining <= 0:
                raise FutureTimeoutError("评测服务分页读取超时")
            timeout = min(timeout, remaining) if isinstance(timeout, (int, float)) else remaining
        resp = self.http.get(f"{self.server_url()}/api/v1/tasks", params=params,
                             verify=False, timeout=timeout)
        resp.raise_for_status()
        data = resp.json()
        if not isinstance(data, dict) or not isinstance(data.get("tasks"), list):
            raise RuntimeError("评测服务 tasks 列表格式错误")
        if data.get("page") is not None and int(data["page"]) != page:
            raise RuntimeError("评测服务未正确执行分页，无法获取完整任务列表")
        if data.get("total") is not None and int(data["total"]) < 0:
            raise RuntimeError("评测服务 total 不能为负数")
        for task in data["tasks"]:
            if not isinstance(task, dict) or not task.get("task_id"):
                raise RuntimeError("评测任务缺少 task_id 或结构错误")
        return data

    def _collect_tasks(self, page_size, filters, deadline=None):
        fetch_page = self._fetch_task_page
        if deadline is not None:
            fetch_page = partial(fetch_page, deadline=deadline)
        first = fetch_page(1, page_size, filters)
        tasks = {}
        expected = None

        def merge(data):
            nonlocal expected
            if data.get("total") is not None:
                expected = max(expected or 0, int(data["total"]))
            for task in data["tasks"]:
                key = str(task["task_id"])
                if key not in tasks or _task_order(task) > _task_order(tasks[key]):
                    tasks[key] = task

        merge(first)
        if expected is not None and len(tasks) >= expected:
            return list(tasks.values())
        # 有完整分页元数据时并发抓取后续页；兼容旧返回缺少 page_size/total 的情况。
        effective_size = first.get("page_size")
        if expected is not None and effective_size and int(effective_size) > 0:
            effective_size = int(effective_size)
            next_page = 2
            while next_page <= (expected + effective_size - 1) // effective_size:
                last_page = (expected + effective_size - 1) // effective_size
                if last_page > 10000:
                    raise RuntimeError("评测服务任务分页超过上限")
                page_map = self._page_executor.map if deadline is None else map
                for data in page_map(
                        lambda page: fetch_page(page, effective_size, filters),
                        range(next_page, last_page + 1)):
                    merge(data)
                next_page = last_page + 1
            if len(tasks) < expected:
                raise RuntimeError("评测服务分页重复或发生变更，任务列表不完整，请刷新重试")
            return list(tasks.values())
        for page in range(2, 10001):
            before = len(tasks)
            data = fetch_page(page, page_size, filters)
            merge(data)
            if expected is not None and len(tasks) >= expected:
                return list(tasks.values())
            if not data["tasks"]:
                if expected is None:
                    return list(tasks.values())
                raise RuntimeError("评测服务分页提前结束，任务列表不完整，请刷新重试")
            if len(tasks) == before:
                raise RuntimeError("评测服务返回重复分页，任务列表不完整，请刷新重试")
        raise RuntimeError("评测服务任务分页超过上限，未返回不完整结果")

    def _task_index(self, name_filter, deadline=None):
        def build_index():
            tasks = self._collect_tasks(100, {"skill_name": name_filter}, deadline=deadline)
            names = None if name_filter is None else {name_filter}
            return _index_latest_tasks(tasks, names)

        return self._task_cache.get(
            ("latest", self.server_url(), name_filter), build_index,
            ttl=self.task_cache_ttl, error_ttl=1)


class HarnessHttpClient:
    def __init__(self, http: HttpTransport, base_url, headers_factory, timeout, logger,
                 cache_ttl=60):
        self.http = http
        self.base_url = base_url
        self.headers_factory = headers_factory
        self.timeout = timeout
        self.logger = logger
        self._cache_ttl = max(float(cache_ttl), 0)
        self._cache = ExpiringReadCache(max_entries=128)

    def fetch_skills(self, first_scene, second_scene, dim_type, dim_name):
        """调用 harness 场景技能接口，返回该场景下的 Skill 列表。"""
        if not first_scene or not second_scene or not dim_name:
            return []
        return self._fetch_list("/scene-activity/scene/skills", {
            "firstScene": first_scene,
            "secondScene": second_scene,
            "dimType": dim_type,
            "dimName": dim_name,
        })

    def fetch_scenes(self, dim_code):
        """查询产品在 harness 中的场景列表（一级/二级场景）。"""
        if not dim_code:
            return []
        return self._fetch_list("/scene-activity/scenes", {"dimCode": dim_code})

    def _fetch_list(self, path, params):
        url = self.base_url().rstrip("/") + path

        def fetch():
            response = self.http.get(
                url, params=params, headers=self.headers_factory(),
                verify=False, timeout=self.timeout())
            self.logger.info(f"[harness] {path}: params={params}, status_code={response.status_code}")
            response.raise_for_status()
            data = response.json() if response.text else {}
            if not isinstance(data, dict):
                raise RuntimeError(f"harness {path} 返回的列表格式错误")
            values = data.get("data")
            if values is not None and not isinstance(values, list):
                raise RuntimeError(f"harness {path} 返回的列表格式错误")
            return values or []

        key = (url, tuple(params.items()))
        return self._cache.get(key, fetch, ttl=self._cache_ttl,
                               empty_ttl=min(self._cache_ttl, 5))


# ── Skill 包解析 ──

class HarnessPackageResolver:
    def __init__(self, catalog: SkillCatalog, harness: HarnessGateway, logger):
        self.catalog = catalog
        self.harness = harness
        self.logger = logger

    def resolve(self, skill_info, offering_ids):
        """优先使用库内包信息，缺失时查询 harness 并回填。"""
        package_url = skill_info.get("skill_package_url")
        version = skill_info.get("version")
        if package_url and version:
            return package_url, version

        package_url, version = self._resolve_harness_package(skill_info, offering_ids)
        skill_id = skill_info.get("skill_id")
        try:
            self.catalog.update_skill_package_info(skill_id, package_url, version)
        except Exception as error:
            self.logger.warning(f"回填 Skill 包信息失败: {skill_id}, {error}")
        return package_url, version

    def _find_package(self, skill_name, scenes, product_name) -> Tuple[str, str]:
        """返回最新可用包的下载地址和版本，未找到时两项均为空字符串。"""
        for first_scene, second_scene in scenes:
            if not first_scene or not second_scene:
                continue
            skills = self.harness.fetch_skills(
                first_scene=first_scene, second_scene=second_scene,
                dim_type="产品级", dim_name=product_name)
            matched = next((s for s in skills if s.get("skillName") == skill_name), None)
            if not matched:
                continue
            # 版本已按上传时间倒序，选择第一个地址和版本号齐全的包。
            for candidate in matched.get("versions") or []:
                if not isinstance(candidate, dict):
                    continue
                package_url = candidate.get("downloadUrl")
                version = candidate.get("version")
                if package_url and version:
                    return package_url, version
        return "", ""

    def _resolve_harness_package(self, skill_info, offering_ids):
        skill_name = _skill_name(skill_info)
        products = self._products_for_offerings(offering_ids)
        if not products:
            raise ValueError(f"Skill {skill_name} 未找到关联产品，无法在 harness 中定位评测包")

        first_scene = skill_info.get("level1")
        second_scene = skill_info.get("level2")
        preferred_scenes = [(first_scene, second_scene)] if first_scene and second_scene else []

        for offering_id, product_name in products:
            package = self._find_product_package(
                skill_name, offering_id, product_name, preferred_scenes)
            if all(package):
                return package

        product_names = ", ".join(name for _, name in products)
        scene_hint = (f"{first_scene}/{second_scene}" if preferred_scenes else
                      "库内场景为空，已按产品全部场景查询")
        raise ValueError(
            f"Skill {skill_name} 在 harness 中未找到可用包"
            f"（产品: {product_names}，场景: {scene_hint}）")

    def _products_for_offerings(self, offering_ids):
        products = []
        for offering_id in dict.fromkeys(offering_ids or []):
            product = self.catalog.query_product_by_offering_id(offering_id)
            if not product or not product.get("product_name"):
                continue
            products.append((offering_id, product["product_name"]))
        return products

    def _find_product_package(self, skill_name, offering_id, product_name,
                              preferred_scenes) -> Tuple[str, str]:
        package = self._find_package(skill_name, preferred_scenes, product_name)
        if all(package):
            return package
        try:
            scenes = dict.fromkeys(
                (scene.get("firstScene"), scene.get("secondScene"))
                for scene in self.harness.fetch_scenes(offering_id)
            )
        except Exception as error:
            self.logger.warning(f"查询 harness 场景列表失败: offering_id={offering_id}, {error}")
            return package
        other_scenes = [scene for scene in scenes if scene not in preferred_scenes]
        return self._find_package(skill_name, other_scenes, product_name)


# ── 按 Skill 查询与直接提交 ──


def _skill_name(info):
    return info.get("skill_name", info.get("name")) or ""


def _timestamp(value):
    """ISO 时间统一成 UTC 数值；列表中的无时区时间按同一 UTC 基准比较。"""
    if not value:
        return MISSING_TIMESTAMP
    if isinstance(value, datetime):
        parsed = value
    else:
        try:
            parsed = datetime.fromisoformat(str(value).replace("Z", "+00:00"))
        except ValueError:
            return MISSING_TIMESTAMP
    if parsed.tzinfo is None:
        parsed = parsed.replace(tzinfo=timezone.utc)
    return parsed.timestamp()


def _task_order(task):
    # 列表按创建时间返回；按接口说明，以更新时间确定最近变化的评测记录。
    created = _timestamp(task.get("created_at"))
    updated = _timestamp(task.get("updated_at"))
    return (updated if updated != MISSING_TIMESTAMP else created,
            created, str(task.get("task_id") or ""))


def _result_task_modes(task):
    modes = set(task.get("eval_modes") or ())
    modes.update((task.get("mode_states") or {}).keys())
    modes.intersection_update(RESULT_MODES)
    return modes


def _index_latest_tasks(tasks, skill_names=None):
    latest, orders, invalid_names = {}, {}, set()
    for task in tasks:
        name = task.get("skill_name")
        if not name or (skill_names is not None and name not in skill_names):
            continue
        modes = _result_task_modes(task)
        if not modes:
            continue
        order = _task_order(task)
        if order[0] == MISSING_TIMESTAMP:
            invalid_names.add(name)
            continue
        by_mode = latest.setdefault(name, {})
        for mode in modes:
            key = (name, mode)
            if key not in orders or order > orders[key]:
                orders[key] = order
                by_mode[mode] = task
    return {"latest": latest, "invalid_names": list(invalid_names)}


def _indexed_tasks_for_names(index, names):
    if not names.isdisjoint(index["invalid_names"]):
        raise RuntimeError("匹配的评测任务缺少有效 updated_at/created_at，无法判断最新记录")
    return {(name, mode): task for name in names
            for mode, task in index["latest"].get(name, {}).items()}


def _empty_mode():
    return {"status": "not_evaluated", "external_task_id": None,
            "version": None, "report": None, "report_status": "not_available",
            "report_loading": False, "error": None, "report_error": None,
            "created_at": None, "updated_at": None}


class ReportRead(NamedTuple):
    pair: tuple
    report: Any = None
    error: Optional[str] = None
    loading: bool = False


def _skill_status(modes):
    statuses = [value["status"] for value in modes.values()]
    if any(s not in TERMINAL_STATES and s != "not_evaluated" for s in statuses):
        return "processing"
    if any(s in {"failed", "cancelled", "canceled"} for s in statuses):
        return "failed"
    if all(s == "not_evaluated" for s in statuses):
        return "not_evaluated"
    return "done" if all(s == "completed" for s in statuses) else "partial"


def _normalize_agent(value):
    if not value:
        return "codeAgent"
    return "codeAgent" if str(value).lower() == "codeagent" else value


def _quality_case_passed(case):
    """质量用例是否通过：must 级断言全部通过；无断言时按满分判断。"""
    assertions = case.get("assertions") or []
    must = [
        item
        for item in assertions
        if str((item or {}).get("priority") or "").lower() == "must"
    ]
    if must:
        return all(str((item or {}).get("verdict") or "").lower() == "pass"
                   for item in must)
    return case.get("completed") == 100


def _build_trigger_report(payload, version, result, summary=False):
    cases = payload.get("cases") or []
    results = []
    positive_total = positive_hit = negative_total = negative_false = 0
    for case in cases:
        if not isinstance(case, dict):
            continue
        expected = str(case.get("expect") or "").lower() == "triggered"
        actual = bool(case.get("trigger"))
        passed = expected == actual
        if expected:
            positive_total += 1
            positive_hit += int(actual)
        else:
            negative_total += 1
            negative_false += int(actual)
        if summary:
            results.append({"passed": passed})
            continue
        results.append({
            "case_id": case.get("case_id"),
            "task": case.get("task"),
            "type": "positive" if expected else "negative",
            "expect_trigger": expected,
            "actual_trigger": actual,
            "passed": passed,
        })

    metrics = payload.get("metrics") or {}
    total = len(results)
    passed_count = sum(1 for item in results if item["passed"])
    accuracy = (passed_count / total * 100) if total else 0
    report = {
        "positive_trigger_rate": (
            f"{metrics.get('trigger_hit', positive_hit)}/"
            f"{metrics.get('trigger_total', positive_total)}"),
        "negative_false_trigger_rate": (
            f"{metrics.get('false_trigger', negative_false)}/"
            f"{metrics.get('no_trigger_total', negative_total)}"),
        "accuracy": f"{accuracy:.2f}%",
        "model": payload.get("model") or result.get("model") or "",
        "agent": _normalize_agent(payload.get("agent") or result.get("agent")),
        "results": results,
    }
    return {"versions": [version], "reports": {version: {"trigger": report}}}


def _build_quality_report(payload, version, result, summary=False):
    cases = payload.get("cases") or []
    results = []
    for case in cases:
        if not isinstance(case, dict):
            continue
        if summary:
            results.append({"score": case.get("completed"), "cost_time": case.get("cost_time"),
                            "passed": _quality_case_passed(case), "assertions": case.get("assertions") or []})
            continue
        predict = case.get("predict") or {}
        results.append({
            "case_id": case.get("case_id"),
            "task": case.get("task"),
            "expect": case.get("expect"),
            "expect_items": case.get("expect_items") or [],
            "output": predict.get("output"),
            "score": case.get("completed"),
            "cost_time": case.get("cost_time"),
            "passed": _quality_case_passed(case),
            "reason": case.get("reason"),
            "assertions": case.get("assertions") or [],
            "trace_path": case.get("trace_path") or "",
            "tokens": case.get("tokens"),
        })

    metrics = payload.get("metrics") or {}
    if metrics.get("pass_rate") is not None:
        pass_rate = float(metrics["pass_rate"])
    elif results:
        pass_rate = sum(1 for item in results if item["passed"]) / len(results)
    else:
        pass_rate = 0.0
    if metrics.get("total_cost_time") is not None:
        total_cost_time = float(metrics["total_cost_time"])
    else:
        total_cost_time = sum(float(item.get("cost_time") or 0) for item in results)
    report = {
        "pass_rate": f"{pass_rate * 100:.2f}%",
        "total_cost_time": f"{total_cost_time:.2f}s",
        "total_tokens": metrics.get("total_tokens"),
        "avg_tokens": metrics.get("avg_tokens"),
        "model": payload.get("model") or result.get("model") or "",
        "agent": _normalize_agent(payload.get("agent") or result.get("agent")),
        "results": results,
    }
    return {"versions": [version], "reports": {version: {"quality": report}}}


def _build_db_report(mode, result, summary=False):
    """把 co_mlops.t_skill_eval_result.report_data 还原为原报告接口的结构。"""
    if not result:
        return None
    report_data = result.get("report_data")
    if isinstance(report_data, (str, bytes)) and report_data.strip():
        # 兼容部分数据库驱动把 JSON 列作为文本返回的情况。
        report_data = json.loads(report_data)
    if not isinstance(report_data, dict):
        return None
    if mode == "STATIC":
        report = report_data.get("STATIC")
        if report is None and ("grade" in report_data or "dimensions" in report_data):
            report = report_data
        return report if isinstance(report, dict) else None

    payload = report_data.get(mode)
    if not isinstance(payload, dict):
        # 兼容库中已直接存放完整报告结构的情况。
        return report_data if "reports" in report_data else None
    if not payload.get("cases") and "reports" in payload:
        return payload

    version = str(result.get("result_version") or payload.get("version") or "")
    if mode == "TRIGGER":
        return _build_trigger_report(payload, version, result, summary=summary)
    return _build_quality_report(payload, version, result, summary=summary)


_REPORT_SUMMARY_FIELDS = frozenset({
    "grade", "total", "percent", "positive_trigger_rate", "negative_false_trigger_rate",
    "accuracy", "pass_rate", "total_cost_time", "score", "total_cases", "passed_cases",
    "failed_cases", "total_score", "overall_score", "average_score", "avg_score", "max_score", "max",
})
_REPORT_WRAPPER_FIELDS = frozenset({
    "reports", "report", "report_data", "report_json", "evaluation_result", "data", "versions", "result", "results",
    "summary", "overall", "metrics",
})
_REPORT_VERSION_KEY = re.compile(r"v?[0-9]+\.[0-9]+(?:\.[0-9]+)*(?:[-+][\w.-]+)?", re.I)
_REPORT_NUMBER = re.compile(r"[-+]?[0-9]+(?:\.[0-9]+)?")


def _report_number(value):
    if isinstance(value, str) and _REPORT_NUMBER.fullmatch(value.strip()):
        value = float(value)
    if type(value) in (int, float) and math.isfinite(value):
        return value
    return None


def _quality_summary_score(case):
    result = case.get("result")
    result_score = result.get("score") if isinstance(result, dict) else None
    fields = (case.get("score"), case.get("overall_score"), case.get("total_score"), result_score)
    return _report_number(next((value for value in fields if value is not None), None))


def _summarize_report_cases(cases, mode):
    rows = [case for case in cases if isinstance(case, dict)]
    summary = {
        "total": len(cases),
        "passed": sum(case.get("passed") is True for case in rows),
        "failed": sum(case.get("passed") is False for case in rows),
    }
    if mode == "QUALITY":
        scores = [score for score in map(_quality_summary_score, rows) if score is not None]
        summary["scores"] = {
            "count": len(scores),
            "average": sum(scores) / len(scores) if scores else None,
            "minimum": min(scores) if scores else None,
            "maximum": max(scores) if scores else None,
        }
        assertions = [
            item
            for case in rows
            if isinstance(case.get("assertions"), list)
            for item in case["assertions"]
            if isinstance(item, dict)
        ]
        verdicts = [str(item.get("verdict") or "").strip().lower() for item in assertions]
        summary["assertions"] = {
            "total": len(assertions),
            "passed": verdicts.count("pass"),
            "failed": verdicts.count("fail"),
            "failed_must": sum(verdict == "fail" and str(item.get("priority")).lower() == "must"
                               for item, verdict in zip(assertions, verdicts)),
        }
    return summary


def _report_summary(report, mode, depth=0):
    """保留列表指标和报告版本，汇总用例以避免发送用例内容。"""
    if depth > 12:
        return {}
    if isinstance(report, str):
        try:
            report = json.loads(report.lstrip("\ufeff"))
        except ValueError:
            return {}
    if isinstance(report, list):
        return {"case_summary": _summarize_report_cases(report, mode)}
    if not isinstance(report, dict):
        return {}

    summary = {
        key: value
        for key, value in report.items()
        if key in _REPORT_SUMMARY_FIELDS and isinstance(value, (str, int, float, bool))
    }
    for key, value in report.items():
        if key == "results" and isinstance(value, list):
            summary["case_summary"] = _summarize_report_cases(value, mode)
        elif key == "versions" and isinstance(value, list):
            summary[key] = [version for version in value if isinstance(version, str)]
        elif key == "reports" and isinstance(value, dict):
            version_ids = report.get("versions")
            if not isinstance(version_ids, list):
                version_ids = []
            versions = [part for part in version_ids if isinstance(part, str) and part in value]
            summary[key] = ({version: _report_summary(value[version], mode, depth + 1) for version in versions}
                            if versions else _report_summary(value, mode, depth + 1))
        elif isinstance(value, (dict, str)):
            if key in _REPORT_WRAPPER_FIELDS or key.strip().upper() == mode or _REPORT_VERSION_KEY.fullmatch(key):
                summary[key] = _report_summary(value, mode, depth + 1)

    if mode == "QUALITY":
        fields = ("dimensions", "dimension_scores", "scores", "criteria")
        dimensions = next((report[key] for key in fields if report.get(key) is not None), None)
        if isinstance(dimensions, (dict, list)):
            summary["dimension_count"] = len(dimensions)
    return summary


class SkillEvaluationDbGateway:
    """结果查询改读 co_mlops 数据库；触发评测仍由 HTTP 网关负责。"""

    def __init__(self, store, logger):
        self.store = store
        self.logger = logger
        self._task_reader = TaskReader(self._load_latest_tasks, "co_mlops", timeout=2, max_workers=2, retry_delay=10)
        self._report_cache = ExpiringReadCache(max_entries=1024, copy_value=None)
        self._summary_cache = ExpiringReadCache(max_entries=1024, copy_value=None)
        self._summary_executor = ThreadPoolExecutor(max_workers=2)
        self._summary_lock = threading.Lock()
        self._summary_jobs = {}  # (mode, task_id, updated_at) -> 共享批次 Future

    @staticmethod
    def _report_from_row(mode, row):
        report = _build_db_report(mode, row)
        return [] if report is None else [report]

    def fetch_latest_tasks_by_mode(self, skill_names) -> dict:
        return self._task_reader.read(skill_names)

    def fetch_report(self, mode, external_task_id, updated_at=None):
        pair = (mode, external_task_id, str(updated_at or ""))
        cached = self._report_cache.get(("full", pair),
                                        lambda: self._read_report(mode, external_task_id),
                                        ttl=30, empty_ttl=0.5, error_ttl=2)
        return cached[0] if cached else None

    def fetch_reports(self, pairs, report_view):
        if report_view in {"summary", "page_summary"}:
            yield from self._fetch_summaries(pairs, wait_timeout=0.2 if report_view == "summary" else 0)
            return
        cached = {pair: self._report_cache.get_cached((report_view, pair)) for pair in pairs}
        missing = [pair for pair, value in cached.items() if value is None]
        try:
            rows = self.store.fetch_results(pair[1] for pair in missing) if missing else {}
        except Exception as error:
            self.logger.warning(f"批量读取 Skill 评测报告失败: report_count={len(missing)}, {error}")
            rows = None

        for pair, value in cached.items():
            mode, task_id, _ = pair
            try:
                if value is None:
                    if rows is None:
                        yield ReportRead(pair, error="获取报告失败，请稍后刷新")
                        continue
                    row = rows.get(str(task_id))
                    value = self._report_cache.get(
                        (report_view, pair), partial(self._report_from_row, mode, row),
                        ttl=30, empty_ttl=0.5, error_ttl=2)
                if not value and len(cached) == 1:
                    reason = "cached_empty"
                    if pair in missing:
                        reason = "mode_data_missing" if rows.get(str(task_id)) else "result_row_missing"
                    self.logger.info(f"Skill 评测详情暂无报告: mode={mode}, task_id={task_id}, "
                                     f"source=co_mlops, reason={reason}")
                yield ReportRead(pair, report=value[0] if value else None)
            except Exception as error:
                self.logger.warning(f"解析 Skill 评测报告失败: mode={mode}, task_id={task_id}, {error}")
                yield ReportRead(pair, error="获取报告失败，请稍后刷新")

    def fetch_page_summaries(self, pairs, timeout):
        return self._fetch_summaries(pairs, wait_timeout=timeout)

    def _load_latest_tasks(self, names):
        tasks = self.store.fetch_tasks_by_skill_names(names)
        return _indexed_tasks_for_names(_index_latest_tasks(tasks, names), names)

    def _read_report(self, mode, task_id):
        report = _build_db_report(mode, self.store.fetch_result(task_id))
        return [] if report is None else [report]

    def _fetch_summaries(self, pairs, wait_timeout):
        cached = {pair: self._summary_cache.get_cached(pair) for pair in pairs}
        missing = [pair for pair, value in cached.items() if value is None]
        if missing:
            jobs = self._start_summary_query(missing)
            if jobs and wait_timeout > 0:
                # 整页共用一个等待窗口，单个慢任务不延长总预算。
                wait(jobs, timeout=wait_timeout)
        for pair, value in cached.items():
            if value is None:
                value = self._summary_cache.get_cached(pair)
            yield ReportRead(pair, *value) if value is not None else ReportRead(pair, loading=True)

    def _start_summary_query(self, pairs):
        with self._summary_lock:
            active = {key: job for key, job in self._summary_jobs.items() if not job.done()}
            self._summary_jobs = active
            jobs = {active[pair] for pair in pairs if pair in active}
            missing = [
                pair
                for pair in pairs
                if pair not in active and self._summary_cache.get_cached(pair) is None
            ]
            # 限制在途批次数，防止快速连续翻页积累无限队列。
            if missing and len(set(active.values())) < 4:
                job = self._summary_executor.submit(self._load_summaries, missing)
                jobs.add(job)
                for pair in missing:
                    active[pair] = job
            return jobs

    def _load_summaries(self, pairs):
        started = time.monotonic()
        try:
            rows = self.store.fetch_summary_results(pair[1] for pair in pairs)
        except Exception as error:
            self.logger.warning(f"后台 Skill 评测摘要查询失败: reports={len(pairs)}, {error}")
            rows = None

        queried = time.monotonic()
        for pair in pairs:
            mode, task_id, _ = pair
            report, message = None, None
            if rows is None:
                message = "获取报告摘要失败，请稍后刷新"
            else:
                try:
                    report = _build_db_report(mode, rows.get(str(task_id)), summary=True)
                    if report is not None:
                        report = _report_summary(report, mode)
                except Exception as error:
                    self.logger.warning(f"解析 Skill 评测摘要失败: mode={mode}, task_id={task_id}, {error}")
                    message = "解析报告摘要失败"

            value = (report, message)
            self._summary_cache.get(pair, lambda: value, ttl=30 if report is not None else 1)
        finished = time.monotonic()
        self.logger.info(
            f"后台 Skill 评测摘要完成: reports={len(pairs)}, "
            f"db_ms={(queried - started) * 1000:.0f}, summary_ms={(finished - queried) * 1000:.0f}")


class SkillEvaluationService:
    _MAX_FALLBACK_REPORTS = 100 * len(RESULT_MODES)
    _MAX_PAGE_TASK_JOBS = 4
    _PAGE_WAIT_SECONDS = 1.2  # 兼容旧前端的 page_ready 接续请求
    _PAGE_SUMMARY_WAIT_SECONDS = 5.0
    _CATALOG_SECONDS = 5

    def __init__(self, catalog: SkillCatalog, packages: PackageResolver,
                 gateway: EvaluationGateway, modes: ModeRegistry,
                 states: TaskStatePolicy, logger, max_workers=6, results=None):
        self.catalog = catalog
        self.packages = packages
        self.gateway = gateway
        self.modes = modes
        self.states = states
        self.logger = logger
        self.results = results or gateway
        self.max_workers = max(1, int(max_workers))
        self._report_executor = ThreadPoolExecutor(max_workers=self.max_workers)
        fallback = getattr(gateway, "fetch_fallback_tasks_by_mode", None)
        self._fallback_tasks = (TaskReader(fallback, "评测服务", timeout=5, max_workers=2)
                                if self.results is not gateway and callable(fallback) else None)
        # 缓存目录和重名校验，保留深拷贝以隔离响应中的状态、报告等可变字段。
        self._page_catalog = ExpiringReadCache(max_entries=64, max_bytes=8 * 1024 * 1024)
        self._page_task_cache = ExpiringReadCache(max_entries=128, copy_value=None)
        self._page_task_executor = ThreadPoolExecutor(max_workers=2)
        self._page_task_lock = threading.Lock()
        self._page_task_jobs = {}
        self._page_task_generation = 0
        self._fallback_report_cache = ExpiringReadCache(max_entries=1024, copy_value=None)
        self._fallback_report_lock = threading.Lock()
        self._fallback_report_queue = OrderedDict()
        self._fallback_report_futures = {}
        self._fallback_report_workers = 0

    def get_evaluable_skills(self, offering_id=None, pdu=None, department=None,
                             keyword=None, page=1, page_size=10):
        offering_ids = self._validate_scope(offering_id, pdu, department)
        return self.catalog.query_evaluable_skills(
            offering_ids, keyword=keyword, page=page, page_size=page_size)

    def get_skill_eval_modes(self):
        return self.modes.describe()

    def get_skill_eval_results(self, offering_id=None, pdu=None, department=None,
                               keyword=None, page=1, page_size=10,
                               include_reports=True, skill_ids=None, report_view="full", report_mode=None):
        """查询目录开发已完成的 Skill；分页及 total 由目录状态过滤后的查询提供。

        每个维度单独选择最新任务，未评测也占一个固定维度。

        不按 creator 过滤；同一 Skill 的不同维度允许来自不同任务、不同版本。
        最新任务失败/运行中时不回退旧的成功报告，以免把旧结果当成新结果。
        """
        if report_view not in {"full", "summary", "page_summary", "page_ready"}:
            raise ValueError("report_view 必须为 full、summary、page_summary 或 page_ready")
        if report_mode is not None and report_mode not in RESULT_MODES:
            raise ValueError("report_mode 必须为 STATIC、TRIGGER 或 QUALITY")
        started = time.monotonic()
        query_id = uuid4().hex[:8]
        self.logger.info(f"Skill 评测结果查询开始: query_id={query_id}, page={page}, page_size={page_size}, "
                         f"include_reports={include_reports}, report_view={report_view}, report_mode={report_mode}")
        offering_ids = self._validate_scope(offering_id, pdu, department)
        self.logger.info(f"Skill 评测范围查询完成: query_id={query_id}, products={len(offering_ids)}, "
                         f"scope_ms={(time.monotonic() - started) * 1000:.0f}")
        page_summary = report_view in {"page_summary", "page_ready"}
        result, by_name = self._read_catalog(
            offering_ids, keyword, page, page_size, skill_ids, page_summary, query_id)
        skills = result["items"]
        catalog_done = time.monotonic()
        self.logger.info(f"Skill 评测目录查询完成: query_id={query_id}, skills={len(skills)}, "
                         f"catalog_ms={(catalog_done - started) * 1000:.0f}")
        # 列表首请求直接等到摘要可用。只限制任务与摘要的合计等待时间，超时保留进度。
        deadline = None
        if page_summary:
            budget = self._PAGE_SUMMARY_WAIT_SECONDS if report_view == "page_summary" else self._PAGE_WAIT_SECONDS
            deadline = catalog_done + budget
            result.update(tasks_loading=False, reports_loading=False, tasks_error=None)
        if not by_name:
            return result

        if page_summary:
            snapshot = self._read_page_tasks(by_name, query_id, include_reports, report_mode, deadline)
            if snapshot is None or snapshot[2]:
                result.update(tasks_loading=snapshot is None, tasks_error=snapshot[2] if snapshot else None)
                for item in by_name.values():
                    item["status"] = "unknown"
                    for mode in item["modes"].values():
                        mode["status"] = "unknown"
                self.logger.info(f"Skill 评测分页目录返回: query_id={query_id}, skills={len(skills)}, "
                                 f"tasks_loading={snapshot is None}, "
                                 f"total_ms={(time.monotonic() - started) * 1000:.0f}")
                return result
            latest, via_http, _ = snapshot
            latest = dict(latest)
            source = self.gateway if via_http else self.results
        else:
            latest, source = self._read_result_tasks(by_name, query_id)
        tasks_done = time.monotonic()
        source_name = "http" if source is self.gateway else "co_mlops"
        self.logger.info(f"Skill 评测任务聚合完成: query_id={query_id}, source={source_name}, modes={len(latest)}, "
                         f"tasks_ms={(tasks_done - catalog_done) * 1000:.0f}")
        view = "page_summary" if page_summary else report_view
        report_count = self._apply_result_tasks(by_name, latest, include_reports, view, report_mode, source,
                                                prepared=page_summary, deadline=deadline)
        for item in by_name.values():
            item["status"] = _skill_status(item["modes"])
        if page_summary:
            result["reports_loading"] = any(mode["report_loading"] for item in by_name.values()
                                            for mode in item["modes"].values())
            ready_count = sum(mode["report_status"] == "ready"
                              for item in by_name.values() for mode in item["modes"].values())
            self.logger.info(f"Skill 评测整页摘要: query_id={query_id}, ready_count={ready_count}, "
                             f"reports_loading={result['reports_loading']}")

        finished = time.monotonic()
        self.logger.info(
            f"Skill 评测结果查询耗时: query_id={query_id}, include_reports={include_reports}, skills={len(skills)}, "
            f"reports={report_count}, report_view={report_view}, report_mode={report_mode}, "
            f"catalog_ms={(catalog_done - started) * 1000:.0f}, "
            f"tasks_ms={(tasks_done - catalog_done) * 1000:.0f}, "
            f"reports_ms={(finished - tasks_done) * 1000:.0f}, "
            f"total_ms={(finished - started) * 1000:.0f}")
        return result

    def create_skill_eval_batch(self, skill_ids, modes, offering_id=None, pdu=None,
                                department=None, batch_name=None, creator=None,
                                model=None, agent=None, description=None):
        """兼容旧入口名称；直接提交，不创建本地批次或任务。

        batch_name 仅为兼容旧调用保留。
        提交超时不自动重试：服务端可能已接收，避免重复触发。
        """
        offering_ids = self._validate_scope(offering_id, pdu, department)
        modes = self.modes.validate(modes)
        infos, scope_map = self._validate_selected_skills(skill_ids, offering_ids)
        prepared = self._prepare_skill_packages(infos, scope_map)
        items = [
            {"skill_id": skill["skill_id"], "skill_name": skill["skill_name"],
             "version": skill["version"], "modes": {}}
            for skill in prepared
        ]
        submit = partial(self._submit_evaluation, creator=creator or "system",
                         model=model, agent=agent, description=description)
        submitted = 0
        with ThreadPoolExecutor(max_workers=self.max_workers) as executor:
            futures = [
                executor.submit(submit, (index, mode, skill))
                for index, skill in enumerate(prepared)
                for mode in modes
            ]
            for future in futures:
                index, mode, value = future.result()
                items[index]["modes"][mode] = value
                submitted += value["submission_status"] == "submitted"
        total_count = len(futures)
        with self._page_task_lock:
            self._page_task_generation += 1
            self._page_task_cache.clear()
            self._page_catalog.clear()
        return {"skill_count": len(items), "total_count": total_count,
                "submitted_count": submitted, "unconfirmed_count": total_count - submitted,
                "modes": modes, "items": items}

    def _prepare_skill_packages(self, infos, scope_map):
        prepared = []
        errors = []
        # 所有包在提交前统一校验；校验失败时尚未触发任何外部评测。
        for skill_id, info in infos.items():
            name = _skill_name(info)
            try:
                package_url, version = self.packages.resolve(info, scope_map[skill_id])
                if not package_url or not version:
                    raise ValueError("缺少包地址或版本号")
                prepared.append({"skill_id": skill_id, "skill_name": name,
                                 "skill_package_url": package_url, "version": version})
            except Exception as error:
                errors.append(f"{name}({error})")
        if errors:
            raise ValueError("以下 Skill 无法解析评测包: " + ", ".join(errors))
        return prepared

    def _submit_evaluation(self, entry, *, creator, model, agent, description):
        index, mode, skill = entry
        try:
            response = self.gateway.trigger(mode, skill, creator, model=model, agent=agent,
                                            description=description)
            if not isinstance(response, dict) or not response.get("task_id"):
                raise RuntimeError("评测服务未返回 task_id，需刷新确认是否已接收")
        except Exception as error:
            self.logger.error(f"提交 Skill 评测未确认: skill_id={skill['skill_id']}, "
                              f"mode={mode}, error={error}")
            return index, mode, {
                "submission_status": "unconfirmed",
                "error": "未确认提交成功，请先刷新结果，再决定是否重试",
            }
        return index, mode, {"submission_status": "submitted", "error": None}

    def _validate_scope(self, offering_id=None, pdu=None, department=None):
        if sum(bool(value) for value in (offering_id, pdu, department)) != 1:
            raise ValueError("pdu、department、offering_id必须且只能传一个")
        offering_ids = self.catalog.query_scope_offering_ids(offering_id, pdu, department)
        if not offering_ids:
            raise ValueError("指定范围内没有产品")
        return offering_ids

    def _validate_selected_skills(self, skill_ids, offering_ids):
        if not skill_ids:
            raise ValueError("skill_ids 不能为空")
        ordered_ids = list(dict.fromkeys(skill_ids))
        infos = self.catalog.query_skill_infos_by_ids(ordered_ids)
        scope_map = self.catalog.query_skill_scope_products(ordered_ids, offering_ids)
        invalid = []
        for skill_id in ordered_ids:
            info = infos.get(skill_id)
            if not info:
                invalid.append(f"{skill_id}(不存在)")
            elif not scope_map.get(skill_id):
                invalid.append(f"{skill_id}(不属于当前范围)")
            elif info.get("status") != "已完成":
                invalid.append(f"{skill_id}(状态非已完成)")
            elif not _skill_name(info):
                invalid.append(f"{skill_id}(缺少 Skill 名称)")
        if invalid:
            raise ValueError("以下 Skill 不可评测: " + ", ".join(invalid))
        owners = self.catalog.query_skill_eval_name_owners(
            [_skill_name(infos[skill_id]) for skill_id in ordered_ids])
        ambiguous = [name for name, ids in owners.items() if len(set(ids)) > 1]
        if ambiguous:
            raise ValueError("外部任务仅含 skill_name，以下名称对应多个 Skill，无法可靠关联: "
                             + ", ".join(sorted(ambiguous)))
        return {skill_id: infos[skill_id] for skill_id in ordered_ids}, scope_map

    def _mode_result(self, task, mode):
        value = _empty_mode()
        value.update({
            "status": self.states.resolve(task, mode),
            "external_task_id": task["task_id"],
            "version": task.get("version"),
            "created_at": task.get("created_at"),
            "updated_at": task.get("updated_at"),
        })
        context = task.get("state_context") or {}
        if isinstance(context, dict):
            error = context.get(mode) or context.get("error")
        else:
            error = context
        mode_state = (task.get("mode_states") or {}).get(mode) or {}
        value["error"] = mode_state.get("error") or error or None
        return value

    def _load_report(self, pair, report_view="full", fallback=False):
        mode, task_id, updated_at = pair
        try:
            if fallback:
                report = self.gateway.fetch_report(mode, task_id, updated_at=updated_at, timeout=3)
            else:
                report = self.results.fetch_report(mode, task_id, updated_at=updated_at)
            if report_view in {"summary", "page_summary"} and report is not None:
                report = _report_summary(report, mode)
            return ReportRead(pair, report=report)
        except Exception as error:
            self.logger.warning(f"获取 Skill 评测报告失败: mode={mode}, task_id={task_id}, {error}")
            return ReportRead(pair, error="获取报告失败，请稍后刷新")

    def _read_catalog(self, offering_ids, keyword, page, page_size, skill_ids, cache_page, query_id):
        def load():
            result = self._query_result_page(offering_ids, keyword, page, page_size, skill_ids)
            skills = result["items"]
            return result, self._matchable_result_skills(skills) if skills else {}

        # 每次已重新校验产品范围。按 ID 的详情、状态刷新和提交前查询始终读实时目录。
        if not cache_page or skill_ids is not None:
            return load()
        key = (frozenset(offering_ids), keyword, int(page), int(page_size))
        cached = self._page_catalog.get_cached(key)
        self.logger.info(f"Skill 评测分页目录缓存: query_id={query_id}, hit={cached is not None}")
        if cached is not None:
            return cached
        return self._page_catalog.get(key, load, ttl=self._CATALOG_SECONDS)

    def _read_page_tasks(self, by_name, query_id, include_reports, report_mode, deadline=None):
        names = frozenset(by_name)
        with self._page_task_lock:
            key = (self._page_task_generation, names)
            cached = self._page_task_cache.get_cached(key)
            if cached is not None:
                return cached
            self._page_task_jobs = {key: future for key, future in self._page_task_jobs.items() if not future.done()}
            if key not in self._page_task_jobs and len(self._page_task_jobs) < self._MAX_PAGE_TASK_JOBS:
                self._page_task_jobs[key] = self._page_task_executor.submit(
                    self._prepare_page_tasks, key, query_id, include_reports, report_mode)
            job = self._page_task_jobs.get(key)
        if deadline is None or job is None:
            return None
        # 必须先释放锁，后台任务回填快照也要获取同一把锁。
        wait([job], timeout=max(0, deadline - time.monotonic()))
        return self._page_task_cache.get_cached(key)

    def _prepare_page_tasks(self, key, query_id, include_reports, report_mode):
        generation, names = key
        started = time.monotonic()
        try:
            latest, source = self._read_result_tasks(names, query_id)
            modes = [(key, self._mode_result(task, key[1])) for key, task in latest.items()]
            snapshot = (modes, source is self.gateway, None)
        except Exception as error:
            self.logger.warning(f"Skill 评测分页任务查询失败: query_id={query_id}, {error}")
            snapshot = ([], False, "评测状态暂时无法读取，请重试")
        with self._page_task_lock:
            if generation != self._page_task_generation:
                return
            changing = any(value["status"] not in TERMINAL_STATES for _, value in snapshot[0])
            ttl = 5 if snapshot[2] else (3 if changing else 30)
            self._page_task_cache.get(key, lambda: snapshot, ttl=ttl)
        if snapshot[2]:
            return

        self.logger.info(f"Skill 评测分页任务准备完成: query_id={query_id}, modes={len(modes)}, "
                         f"source={'http' if source is self.gateway else 'co_mlops'}, "
                         f"tasks_ms={(time.monotonic() - started) * 1000:.0f}")
        if include_reports:
            reports = {
                (mode, value["external_task_id"], str(value.get("updated_at") or "")): []
                for (_, mode), value in modes
                if value["status"] == "completed" and (report_mode is None or mode == report_mode)
            }
            if reports:
                self._fill_reports(reports, "page_summary", source)

    def _read_result_tasks(self, by_name, query_id):
        try:
            return self._latest_result_tasks(by_name), self.results
        except SkillEvaluationTaskUnavailable as error:
            if self._fallback_tasks is None:
                raise
            self.logger.warning(f"Skill 评测任务改由评测服务读取: query_id={query_id}, reason={error}")
            try:
                return self._fallback_tasks.read(by_name), self.gateway
            except SkillEvaluationTaskUnavailable as fallback_error:
                self.logger.warning(f"Skill 评测任务来源暂不可用: query_id={query_id}, reason={fallback_error}")
                raise SkillEvaluationTaskUnavailable("Skill 评测任务暂无法读取，请稍后重试") from fallback_error

    def _query_result_page(self, offering_ids, keyword, page, page_size, skill_ids):
        filters = {
            "keyword": keyword,
            "page": max(int(page), 1),
            "page_size": min(max(int(page_size), 1), 100),
        }
        if skill_ids is not None:
            if len(skill_ids) > 100:
                raise ValueError("skill_ids 一次最多传 100 个")
            filters["skill_ids"] = list(dict.fromkeys(skill_ids))
        result = dict(self.catalog.query_skill_eval_result_skills(offering_ids, **filters))
        skills = []
        for info in result.get("items", []):
            item = dict(info)
            item.update({
                "skill_id": info["skill_id"],
                "skill_name": _skill_name(info),
                "modes": {mode: _empty_mode() for mode in RESULT_MODES},
                "match_status": "unmatched",
                "match_error": None,
                "status": "not_evaluated",
            })
            skills.append(item)
        result["items"] = skills
        return result

    def _matchable_result_skills(self, skills):
        # 名称是否唯一要检查全库，不能只检查当前部门或当前页。
        owners = self.catalog.query_skill_eval_name_owners([item["skill_name"] for item in skills])
        by_name = {}
        for item in skills:
            name = item["skill_name"]
            if not name:
                item["match_status"] = "missing_name"
                item["match_error"] = "Skill 缺少名称，无法匹配评测任务"
            elif len(set(owners.get(name, []))) > 1:
                item["match_status"] = "ambiguous"
                item["match_error"] = "同名对应多个 Skill，外部任务缺少 skill_id，无法可靠关联"
            else:
                by_name[name] = item
        return by_name

    def _latest_result_tasks(self, by_name):
        fetch_by_mode = getattr(self.results, "fetch_latest_tasks_by_mode", None)
        if callable(fetch_by_mode):
            return fetch_by_mode(by_name)

        # 兼容仍返回任务列表的网关，通过同一套规则挑选每个维度。
        fetch_latest = getattr(self.results, "fetch_latest_tasks", None)
        if callable(fetch_latest):
            tasks = fetch_latest(by_name)
        else:
            name_filter = next(iter(by_name)) if len(by_name) == 1 else None
            fetch_all = getattr(self.results, "fetch_all_tasks")
            tasks = fetch_all(skill_name=name_filter)
        names = set(by_name)
        return _indexed_tasks_for_names(_index_latest_tasks(tasks, names), names)

    def _apply_result_tasks(self, by_name, latest, include_reports, report_view, report_mode, source,
                            prepared=False, deadline=None):
        pending_reports = {}
        for (name, mode), task in latest.items():
            item = by_name[name]
            item["match_status"] = "matched"
            value = dict(task) if prepared else self._mode_result(task, mode)
            item["modes"][mode] = value
            if value["status"] != "completed":
                continue
            value["report_status"] = "unloaded"
            if include_reports and (report_mode is None or mode == report_mode):
                pair = (mode, value["external_task_id"], str(value.get("updated_at") or ""))
                pending_reports.setdefault(pair, []).append(value)
        # 只读当前页的最新报告，避免对所有历史任务逐个读取报告。
        if pending_reports:
            self._fill_reports(pending_reports, report_view, source, detail=report_mode is not None,
                               deadline=deadline)
        return len(pending_reports)

    def _fill_reports(self, pending_reports, report_view, source, detail=False, deadline=None):
        fetch_reports = getattr(source, "fetch_reports", None)
        page_summary = report_view == "page_summary"
        remaining = max(0, deadline - time.monotonic()) if deadline is not None else 0
        page_reader = getattr(source, "fetch_page_summaries", None)
        if source is not self.results or (page_summary and source is self.gateway):
            reports = self._fetch_fallback_reports(pending_reports, "summary" if page_summary else report_view,
                                                   priority=detail and report_view == "full",
                                                   wait_timeout=remaining if page_summary else 0.2)
        elif page_summary and callable(page_reader):
            reports = page_reader(pending_reports, remaining)
        elif callable(fetch_reports):
            reports = fetch_reports(pending_reports, report_view)
        else:
            reports = self._report_executor.map(partial(self._load_report, report_view=report_view), pending_reports)
        for lookup in reports:
            pair, report, error = lookup[:3]
            report_status = "error" if error else ("ready" if report is not None else "pending")
            for value in pending_reports[pair]:
                value.update(report=report, report_error=error, report_status=report_status,
                             report_loading=getattr(lookup, "loading", False))

    def _fetch_fallback_reports(self, pairs, report_view, priority=False, wait_timeout=0.2):
        keys = [(report_view, pair) for pair in pairs]
        with self._fallback_report_lock:
            for key in keys:
                if self._fallback_report_cache.get_cached(key) is not None:
                    continue
                if key not in self._fallback_report_futures:
                    limit = self._MAX_FALLBACK_REPORTS + int(priority)
                    if len(self._fallback_report_futures) >= limit:
                        continue
                    future = Future()
                    self._fallback_report_queue[key] = future
                    self._fallback_report_futures[key] = future
                if priority and key in self._fallback_report_queue:
                    self._fallback_report_queue.move_to_end(key, last=False)
            workers = min(len(self._fallback_report_queue), self.max_workers - self._fallback_report_workers)
            for _ in range(workers):
                self._report_executor.submit(self._drain_fallback_reports)
                self._fallback_report_workers += 1
            futures = {key: self._fallback_report_futures[key] for key in keys if key in self._fallback_report_futures}
        if futures and wait_timeout:
            wait(futures.values(), timeout=wait_timeout)
        for key in keys:
            cached = self._fallback_report_cache.get_cached(key)
            future = futures.get(key)
            if cached is None and future is not None and future.done():
                cached = future.result()
            yield cached if cached is not None else ReportRead(key[1], loading=True)

    def _drain_fallback_reports(self):
        while True:
            with self._fallback_report_lock:
                if not self._fallback_report_queue:
                    self._fallback_report_workers -= 1
                    return
                key, future = self._fallback_report_queue.popitem(last=False)
            report_view, pair = key
            try:
                value = self._load_report(pair, report_view=report_view, fallback=True)
                self._fallback_report_cache.get(key, lambda: value, ttl=30 if value[1] is not None else 0.5)
            except Exception as error:
                self.logger.warning(f"处理 Skill 评测回退报告失败: mode={pair[0]}, task_id={pair[1]}, {error}")
                value = ReportRead(pair, error="获取报告失败，请稍后刷新")
            with self._fallback_report_lock:
                future.set_result(value)
                self._fallback_report_futures.pop(key)


# ── 评测运行时初始化 ──

@dataclass
class SkillEvaluationRuntime:
    service: SkillEvaluationService


_runtime = None
_runtime_lock = threading.Lock()


def _read_config(key):
    return config_center_utils.get_config_by_key(key)


def _harness_base_url():
    return settings.HARNESS_BASE_URL


def _harness_headers():
    header_config = settings.HeaderConfig
    return {"X-HW-ID": header_config.X_HW_ID,
            "X-HW-APPKEY": decrypt.kms_decrypt(header_config.X_HW_APPKEY),
            "Accept": "application/json"}


def build_runtime():
    config = settings.SkillEvalConfig

    def get_timeout():
        return config.HTTP_TIMEOUT

    urllib3.disable_warnings(urllib3.exceptions.InsecureRequestWarning)
    operator = CoreinsightOperator()
    modes = default_mode_registry(constants.ALLOWED_SKILL_EVAL_MODES)
    server_url = ServerUrlProvider(_read_config, lambda: config.SERVER_URL, runtime_logger)
    gateway = SkillEvaluationHttpClient(
        ThreadLocalHttpTransport(requests.Session), server_url, modes, get_timeout, runtime_logger,
        task_cache_ttl=getattr(config, "TASK_CACHE_TTL", 10),
        report_cache_ttl=getattr(config, "REPORT_CACHE_TTL", 300),
        empty_report_ttl=getattr(config, "EMPTY_REPORT_CACHE_TTL", 0.5),
        page_workers=getattr(config, "TASK_PAGE_WORKERS", 4),
        report_concurrency=getattr(config, "REPORT_HTTP_CONCURRENCY", 8),
        report_cache_max_entries=getattr(config, "REPORT_CACHE_MAX_ENTRIES", 2048),
        report_cache_max_bytes=getattr(config, "REPORT_CACHE_MAX_BYTES", 64 * 1024 * 1024))
    harness = HarnessHttpClient(
        requests, _harness_base_url, _harness_headers, get_timeout, runtime_logger)
    packages = HarnessPackageResolver(operator, harness, runtime_logger)
    states = TaskStatePolicy(constants.SKILL_EVAL_STATE_MAP)
    result_gateway = SkillEvaluationDbGateway(SkillEvalResultOperator(), runtime_logger)
    service = SkillEvaluationService(operator, packages, gateway, modes, states, runtime_logger,
                                     results=result_gateway)
    return SkillEvaluationRuntime(service)


def get_runtime():
    global _runtime
    with _runtime_lock:
        if _runtime is None:
            _runtime = build_runtime()
        return _runtime


def get_evaluable_skills(offering_id=None, pdu=None, department=None,
                         keyword=None, page=1, page_size=10):
    return get_runtime().service.get_evaluable_skills(
        offering_id=offering_id, pdu=pdu, department=department,
        keyword=keyword, page=page, page_size=page_size)


def get_skill_eval_modes():
    return get_runtime().service.get_skill_eval_modes()


def get_skill_eval_results(offering_id=None, pdu=None, department=None,
                           keyword=None, page=1, page_size=10,
                           include_reports=True, skill_ids=None, report_view="full", report_mode=None):
    return get_runtime().service.get_skill_eval_results(
        offering_id=offering_id, pdu=pdu, department=department,
        keyword=keyword, page=page, page_size=page_size,
        include_reports=include_reports, skill_ids=skill_ids,
        report_view=report_view, report_mode=report_mode)


def create_skill_eval_batch(skill_ids, modes, offering_id=None, pdu=None,
                            department=None, batch_name=None, creator=None,
                            model=None, agent=None, description=None):
    return get_runtime().service.create_skill_eval_batch(
        skill_ids=skill_ids, modes=modes, offering_id=offering_id, pdu=pdu,
        department=department, batch_name=batch_name, creator=creator,
        model=model, agent=agent, description=description)


def get_skill_eval_batch_list(dept_name=None, product_id=None, pdu_name=None,
                              status=None, keyword=None, creator=None,
                              page=1, page_size=10):
    """旧 Python 导入名兼容；返回 Skill 列表，前端应改用 results。"""
    if status or creator:
        raise ValueError("已改为查询部门开发已完成的 Skill，不再支持批次 status/creator 筛选")
    return get_skill_eval_results(
        offering_id=product_id, pdu=pdu_name, department=dept_name,
        keyword=keyword, page=page, page_size=page_size)

def get_skill_eval_batch_detail(batch_id):
    raise ValueError("已取消批次查询，请改用 /skillEval/results 按范围查询 Skill 结果")
