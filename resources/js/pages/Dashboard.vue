<script setup lang="ts">
import { Badge } from '@/components/ui/badge';
import { Button } from '@/components/ui/button';
import { Input } from "@/components/ui/input";
import { ButtonGroup } from '@/components/ui/button-group';
import {
    Table,
    TableBody,
    TableCell,
    TableHead,
    TableHeader,
    TableRow,
} from '@/components/ui/table';
import {
    Tooltip,
    TooltipContent,
    TooltipProvider,
    TooltipTrigger,
} from '@/components/ui/tooltip';
import AppLayout from '@/layouts/AppLayout.vue';
import { dashboard } from '@/routes';
import { type BreadcrumbItem } from '@/types';
import { Head } from '@inertiajs/vue3';
import { SquarePen, Trash2, Plus } from 'lucide-vue-next';

const breadcrumbs: BreadcrumbItem[] = [
    {
        title: 'Dashboard',
        href: dashboard().url,
    },
];


export interface Tag {
    id: number
    name: string
}
export interface Site {
    id: number
    name: string
    category: string
    username: string
    password: string
    tags: Tag[]
    url: string
}

const data: Site[] = [
    {
        id: 1,
        name: 'Amazon',
        category: 'Shopping',
        username: 'demo@demo.com',
        password: '**********',
        tags: [
            {
                id: 1,
                name: 'Shopping',
            },
        ],
        url: 'https://amazom.com.mx',
    },
    {
        id: 2,
        name: 'Netflix',
        category: 'Multimedia',
        username: 'demo@demo.com',
        password: '**********',
        tags: [
            {
                id: 1,
                name: 'Media',
            },
            {
                id: 2,
                name: 'Series',
            },
        ],
        url: 'https://netflix.com',
    },
    {
        id: 3,
        name: 'Twitter',
        category: 'Socials',
        username: 'demo@demo.com',
        password: '**********',
        tags: [
            {
                id: 1,
                name: 'Social',
            },
        ],
        url: 'https://x.com',
    },
    {
        id: 4,
        name: 'Outlook',
        category: 'Mail',
        username: 'demo@demo.com',
        password: '**********',
        tags: [
            {
                id: 1,
                name: 'Mail',
            },
        ],
        url: 'https://outlook.live.com',
    },
    {
        id: 5,
        name: 'Youtube',
        category: 'Multimedia',
        username: 'demo@demo.com',
        password: '**********',
        tags: [
            {
                id: 1,
                name: 'Media',
            },
        ],
        url: 'https://youtube.com',
    },
    {
        id: 6,
        name: 'Steam',
        category: 'Games',
        username: 'demo',
        password: '**********',
        tags: [
            {
                id: 1,
                name: 'Games',
            },
        ],
        url: 'https://store.steampowered.com/',
    },
]
</script>

<template>
    <Head title="Dashboard" />

    <AppLayout :breadcrumbs="breadcrumbs">
        <div
            class="flex h-full flex-1 flex-col gap-4 overflow-x-auto rounded-xl p-4"
        >
            <div class="flex items-center justify-between py-4">
                <Input
                    class="max-w-sm"
                    placeholder="Search..."
                />
                <Button variant="ghost" class="cursor-pointer">
                    Add <Plus class="w-4 h-4 ms-2" />
                </Button>
            </div>
            <div class="rounded-md border">
                <Table class="text-center">
                    <!-- <TableCaption>A list of your sites.</TableCaption> -->
                    <TableHeader>
                        <TableRow>
                            <TableHead class=""> Site </TableHead>
                            <TableHead>Category</TableHead>
                            <TableHead>Username</TableHead>
                            <TableHead>Password</TableHead>
                            <TableHead>Tags</TableHead>
                            <TableHead>Url</TableHead>
                            <TableHead class="w-[120px]"> Actions </TableHead>
                        </TableRow>
                    </TableHeader>
                    <TableBody>
                        <TableRow v-for="item in data" :key="item.id">
                            <TableCell class="font-medium">{{ item.name }}</TableCell>
                            <TableCell>{{ item.category }}</TableCell>
                            <TableCell>{{ item.username }}</TableCell>
                            <TableCell>{{ item.password }}</TableCell>
                            <TableCell class="flex justify-center gap-1">
                                <Badge variant="outline" v-for="tag in item.tags" :key="tag.id">{{ tag.name }}</Badge>
                            </TableCell>
                            <TableCell>{{ item.url }}</TableCell>
                            <TableCell class="w-[120px]">
                                <ButtonGroup>
                                    <TooltipProvider>
                                        <Tooltip>
                                            <TooltipTrigger :as-child="true">
                                                <Button
                                                    variant="outline"
                                                    size="icon"
                                                    class="cursor-pointer"
                                                >
                                                    <SquarePen
                                                        class="h-4 w-4 text-sky-700"
                                                    />
                                                </Button>
                                            </TooltipTrigger>
                                            <TooltipContent>
                                                <p>Editar</p>
                                            </TooltipContent>
                                        </Tooltip>
                                    </TooltipProvider>
                                    <TooltipProvider>
                                        <Tooltip>
                                            <TooltipTrigger :as-child="true">
                                                <Button
                                                    variant="outline"
                                                    size="icon"
                                                    class="cursor-pointer"
                                                >
                                                    <Trash2
                                                        class="h-4 w-4 text-red-800"
                                                    />
                                                </Button>
                                            </TooltipTrigger>
                                            <TooltipContent>
                                                <p>Eliminar</p>
                                            </TooltipContent>
                                        </Tooltip>
                                    </TooltipProvider>
                                </ButtonGroup>
                            </TableCell>
                        </TableRow>
                    </TableBody>
                </Table>
            </div>
            <!-- <div
                class="relative min-h-[100vh] flex-1 rounded-xl border border-sidebar-border/70 md:min-h-min dark:border-sidebar-border"
            > -->
            <!-- <PlaceholderPattern /> -->
            <!-- </div> -->
        </div>
    </AppLayout>
</template>
